---
title: "ClickHouse 실시간 분석 설계: MergeTree·파티션·머티리얼라이즈드 뷰 기준"
description: "ClickHouse 실시간 OLAP에서 ORDER BY·파티션·머티리얼라이즈드 뷰를 설계하고 write amplification, 중복, 지연 데이터, 백업과 쿼리 비용을 검증하는 기준을 정리한다."
author: heracles-jo
date: 2026-12-18 08:10:00 +0900
categories: [Database, Data Engineering]
tags: [clickhouse, olap, realtime-analytics, mergetree, data-modeling]
image:
  path: https://heracles-jo.github.io/assets/img/posts/clickhouse-realtime-analytics-data-modeling/cover.svg
  alt: "ClickHouse MergeTree의 정렬 키 파티션 머티리얼라이즈드 뷰가 실시간 분석 쓰기와 조회 비용을 나누는 구조"
---

ClickHouse 도입에서 가장 비싼 실수는 서버 크기를 작게 잡는 것이 아니라 **원시 이벤트의 정렬 순서와 집계 경로를 잘못 고정하는 것**이다. 대시보드가 느리면 materialized view를 추가하고, parts가 많으면 partition을 더 잘게 나누고, 중복이 보이면 `FINAL`을 붙이는 식으로 대응하기 쉽다. 하지만 이 조합은 insert마다 더 많은 table에 쓰고 background merge를 늘리며, 늦게 도착한 이벤트와 재전송을 query 시점까지 끌고 온다.

[ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse)의 MergeTree는 insert를 immutable part로 만들고 background에서 병합한다. primary key는 unique constraint가 아니라 granule용 sparse index이며 `ORDER BY`가 기본 sort·primary key 역할을 한다. 2026년 12월 19일 KST 공식 문서 기준 스냅샷이며 과거 Trending 순위를 사후에 꾸미지 않는다.

## 스키마 설계의 출발점은 자주 읽는 범위다

OLTP에서 entity ID를 primary key로 두던 습관을 그대로 옮기면 ClickHouse의 장점을 잃을 수 있다. MergeTree의 `ORDER BY`는 part 내부의 물리적 정렬과 sparse index를 결정한다. 가장 자주 쓰는 filter가 tenant, service, time range라면 `(tenant_id, service, event_time, event_id)` 같은 후보가 자연스럽다. 반대로 대부분의 질의가 시간 전체에서 `event_id` 하나를 찾는다면 다른 순서나 projection·skip index가 필요할 수 있다.

<img src="https://heracles-jo.github.io/assets/img/posts/clickhouse-realtime-analytics-data-modeling/write-read-path.svg" alt="이벤트가 ClickHouse 원본 MergeTree에 part로 기록되고 정렬 키와 파티션으로 pruning된 뒤 materialized view target과 조회 경로로 나뉘는 구조" width="1200" height="760" loading="lazy">
_그림 1. ORDER BY는 읽기 경로, PARTITION BY는 보존·이동 경로, materialized view는 insert 시 계산 경로를 주로 결정한다._

키 후보는 설명이 아니라 실제 query set으로 비교한다.

1. 최근 15분·24시간·30일의 대표 filter와 group by를 수집한다.
2. 각 후보 schema에 같은 분포·cardinality의 데이터를 넣는다.
3. `read_rows`, `read_bytes`, selected parts·marks, p50·p95 latency를 비교한다.
4. insert throughput, part 수, merge CPU와 disk write도 함께 본다.
5. 특정 dashboard를 빠르게 만든 키가 ad hoc·backfill·운영 query를 지나치게 비싸게 하지 않는지 확인한다.

wide event table은 안정된 dimension을 LowCardinality·정수형으로, 시간은 필요한 precision으로 저장하고 반정형 payload는 query 빈도에 따라 분리한다. 최신 상태를 재구성하는 CDC table과 append-only event도 같은 engine·key를 공유할 이유가 없다.

[OLake에서 Iceberg CDC 정합성을 검증한 글](/posts/olake-iceberg-cdc-replication/)처럼 ingest 성공과 분석 의미의 정확성은 다르다. ClickHouse 앞단이 같은 transaction을 재전송하거나 schema evolution 중 type을 바꾸면 빠른 insert가 조용한 중복·변형을 만들 수 있다.

## partition은 query accelerator보다 수명주기 경계에 가깝다

공식 MergeTree 문서는 대부분 partition key가 필요 없고, 필요하더라도 일반적으로 월보다 세밀할 이유가 적다고 설명한다. observability처럼 일 단위 보존·삭제가 중요한 경우는 예외가 될 수 있다. 핵심은 partitioning이 주로 데이터 관리 기법이고, query 성능은 먼저 `ORDER BY`에 의존해야 한다는 점이다.

`PARTITION BY tenant_id`처럼 cardinality가 높은 값을 사용하면 tenant마다 작은 part가 생기고 merge는 같은 partition 안에서만 수행된다. 공식 문서는 지나치게 세분화해 대략 천 개를 넘는 partition을 만드는 구성을 피하라고 경고한다. file·directory·open descriptor, metadata와 작은 part가 늘고 여러 partition을 가로지르는 query가 더 느려진다.

partition은 TTL·규정 삭제, cold storage 이동, backup·restore와 late data가 과거 구간을 다시 여는 빈도를 기준으로 정한다. 일별 dashboard가 있다고 day partition이 필수는 아니다. 월 partition 안에서도 time sort key로 granule pruning이 가능하다. 반대로 짧은 보존 주기와 대규모 backfill이 있다면 day partition의 운영 이득이 파일 수 비용보다 클 수 있다.

## materialized view는 조회 비용을 쓰기 비용으로 옮긴다

ClickHouse의 incremental materialized view는 일반적인 정적 snapshot이 아니라 source table에 block이 insert될 때 query를 실행해 결과를 target table에 쓰는 trigger에 가깝다. 공식 문서가 말하듯 계산 비용을 query time에서 insert time으로 이동시켜 select를 빠르게 만든다. 그러므로 MV를 추가할 때는 “무료 precompute”가 아니라 **새 write path와 복구 대상**을 추가한다고 봐야 한다.

예를 들어 원본 한 번, 5분 aggregate, tenant aggregate, error dimension, search index 성격의 view 네 개를 두면 하나의 ingest가 여러 target part를 만든다. transformation·aggregation·dictionary lookup이 insert latency에 포함되고, target마다 merge와 replication, backup이 필요하다. source insert는 성공했지만 특정 MV가 실패할 때의 정책과 재처리 절차도 명확해야 한다.

원본 query는 재계산이 쉽지만 반복 scan을 지불하고, incremental MV는 빠른 dashboard 대신 insert CPU·target merge·backfill을 지불한다. projection과 refreshable MV도 저장 공간·refresh stale window를 가진다. MV target은 count·sum이면 `SummingMergeTree`, aggregate state면 `AggregatingMergeTree`를 검토하되 key가 틀리면 merge 전후 결과가 달라진다. incremental view는 과거 전체나 dimension 변경을 자동 교정하지 않는다.

[PostHog 통합 제품 관측성](/posts/posthog-unified-product-observability/)에서 event taxonomy 없이 기능을 합치면 데이터 늪이 된다고 본 것처럼, ClickHouse도 dashboard마다 MV를 하나씩 만들면 query는 빨라져도 metric 정의와 storage lifecycle이 분열된다. 공통 semantic definition은 [Apache Ossie 시맨틱 모델](/posts/apache-ossie-semantic-model-interchange/) 같은 별도 계층에서 버전과 owner를 관리하는 편이 안전하다.

## write amplification을 숫자로 관리한다

원본 byte 대비 source·MV target·replica·merge rewrite·backup에 쓰인 byte를 계산한다. 작은 batch는 part와 merge pressure를 늘리고, MV가 많을수록 증폭된다. source·target별 insert bytes, active parts, merge queue, disk writes, replication fetch, MV failure·freshness와 query의 `read_rows`·`read_bytes`를 함께 본다. 큰 batch는 freshness와 retry 범위를 키우므로 client batching·async insert의 p95 freshness까지 측정한다.

## 중복 제거는 즉시 unique constraint가 아니다

ClickHouse는 insert 전에 기존 primary key를 검색하지 않는다. 공식 deduplication 문서는 중복 제거가 part merge에서 일어나는 **eventual process**이므로 어떤 시점에는 같은 sorting key의 row가 함께 존재할 수 있다고 명시한다. `ReplacingMergeTree`는 upsert와 유사한 결과를 만들 수 있지만 merge 전 query가 중복을 볼 수 있다. `FINAL`은 query 시 논리적으로 합치지만 대량 범위에서 비용이 커질 수 있다.

따라서 이벤트와 상태 table의 계약을 나눈다.

- append-only event는 안정된 `event_id`와 producer idempotency key로 재전송을 추적한다.
- 최신 상태 table은 version·deleted marker를 포함한 `ReplacingMergeTree`를 검토한다.
- aggregate는 `argMax(value, version)` 같은 명시적 최신값 query나 aggregate state를 비교한다.
- Kafka·CDC retry의 dedup window와 ClickHouse block deduplication 조건을 문서화한다.
- `OPTIMIZE ... FINAL`을 상시 정합성 도구로 쓰지 않고 maintenance 비용을 측정한다.

원본 재전송률, version 역전, merge 전·후 row 수와 aggregate 차이를 metric으로 만든다. 과거 event time의 row가 오늘 들어오면 과거 partition과 aggregate key가 다시 갱신된다. “최근 5분”이 processing time인지 event time인지, watermark 이후 row를 수정할지 correction 경로로 보낼지 정한다.

## late data와 backfill은 별도 운전 모드다

수개월치 backfill을 production MV에 그대로 흘리면 insert CPU, target parts, merge와 replication이 동시에 치솟는다. staging 또는 기간별 batch로 채우고 key별 aggregate와 min/max event time을 대조한다. concurrency·batch, production CPU·I/O reserve, MV 통과 여부, resume partition과 late event의 version 규칙을 고정해야 재실행 중복을 막을 수 있다.

late-data drill은 지연 시간을 한 값으로 두지 않는다. 정상 지연, watermark 직전, watermark 이후, TTL 경계 밖, 이미 backfill한 key의 더 높은 version을 각각 주입한다. 원본 table에 row가 보이는지뿐 아니라 시간 bucket별 aggregate, distinct key, correction count와 dashboard freshness가 기대한 시점에 바뀌는지 확인한다. MV가 source insert block만 본다는 성질 때문에 과거 dimension 수정이나 target table 재작성은 별도 절차가 필요할 수 있다. 그 절차가 원본 재삽입인지, 임시 target 생성 후 partition 교체인지, query-time correction인지 미리 고른다.

재실행 안전성은 `run_id`, source range, expected row·key 수, 마지막 완료 구간과 checksum을 manifest로 남겨 검증한다. 중간에 worker를 종료한 뒤 같은 구간을 다시 시작하고 raw·aggregate 양쪽에서 중복과 누락을 계산한다. production과 backfill이 같은 aggregate key를 동시에 갱신하는 경우에는 version 우선순위와 cutover 시점을 고정한다. 성공 기준은 작업이 끝났다는 로그가 아니라 **event-time 기준 결과가 기준 query와 일치하고 재실행 후에도 그 차이가 늘지 않는 것**이다.

## backup은 replica와 다르고 restore query까지 검증해야 한다

공식 backup 문서는 replication이 hardware failure에는 도움이 되지만 잘못된 `DROP`, 잘못된 cluster 대상 작업, software bug와 corruption처럼 모든 replica에 퍼지는 오류를 막지 못한다고 설명한다. full·incremental, local·S3 계열 전략 중 하나를 고르는 것보다 실제 restore를 자동화하고 spare cluster에서 정기적으로 연습하라는 권고가 더 중요하다.

<img src="https://heracles-jo.github.io/assets/img/posts/clickhouse-realtime-analytics-data-modeling/operations-gates.svg" alt="ClickHouse 스키마를 부하 재전송 지연 데이터 백필 복원 단계로 검증하는 운영 게이트" width="1200" height="760" loading="lazy">
_그림 2. 정상 ingest benchmark 뒤에 retry·late data·backfill·restore를 이어 붙여야 데이터 모델의 실제 비용이 드러난다._

복원 시험에는 schema, users·roles, source뿐 아니라 MV definition·target, TTL, projection과 replica metadata를 포함한다. 결과, read bytes, freshness와 권한을 원본과 비교한다. [Supabase 셀프호스팅 운영](/posts/supabase-self-hosting-operations/)처럼 archive 생성이 아니라 RTO 안에 dashboard를 되살리는지가 기준이다. 같은 row count라도 part layout에 따라 비용이 달라지므로 [Prometheus query-cost 업그레이드](/posts/prometheus-316-query-cost-upgrade/)처럼 restore 후 대표 query의 scan과 latency도 판정한다.

restore drill은 빈 cluster에 최신 full과 incremental chain을 적용하는 경우, chain 중간 object 하나가 없거나 손상된 경우, 특정 partition만 되돌리는 경우로 나눈다. 복원 직후 background merge·mutation·replication fetch가 몰릴 때 dashboard를 즉시 열 수 있는지, 아니면 warm-up 구간을 선언해야 하는지도 측정한다. row count와 schema hash 외에 tenant·기간별 sum, distinct event, 최신 version과 MV freshness를 원본 snapshot과 대조한다. 권한이 과도하게 복원되거나 dictionary·named collection·secret 연결이 빠져도 데이터 복구 성공으로 판정하지 않는다.

query-cost drill에는 대표 dashboard 외에 넓은 기간의 ad hoc group by, 높은 cardinality filter, `FINAL`, 동시 사용자와 취소된 query를 넣는다. `system.query_log`의 read rows·bytes, memory usage, duration과 selected parts·marks를 fixture별 budget으로 저장한다. 복원 전후, schema 변경 전후와 late-data correction 뒤 같은 query를 실행해 비용 배수를 비교한다. 결과가 맞더라도 scan budget을 크게 넘으면 sort key·projection·MV 설계를 다시 열고, 특정 tenant 하나가 전체 cluster merge와 cache를 밀어내는지도 workload 격리 조건에 포함한다.

## 도입 판단표

합격선은 대표 query의 read bytes가 줄면서 ingest가 유지되고, partition의 TTL·백업 단위와 part 수가 안정되며, MV의 query 절감이 insert·merge 증가보다 큰 상태다. retry·version·late data correction을 재현하고 full·incremental chain을 spare cluster에 복원해야 한다. 모든 query가 `FINAL`에 의존하거나 tenant partition과 MV가 계속 늘면 설계를 다시 연다.

ClickHouse 데이터 모델은 DDL 한 장이 아니라 지속적인 비용 배분표다. **ORDER BY로 어떤 row를 함께 두고, partition으로 어떤 수명주기를 묶고, MV로 어느 계산을 insert 시점에 지불할지** 결정한다. 여기에 retry·late event·backfill·restore 결과를 같은 fixture로 검증할 수 있을 때 실시간 분석은 빠른 demo를 넘어 예측 가능한 운영 시스템이 된다.

## 1차 자료

- [ClickHouse 공식 저장소](https://github.com/ClickHouse/ClickHouse)
- [MergeTree table engine](https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/mergetree)
- [Custom partitioning key](https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/custom-partitioning-key)
- [Incremental materialized view](https://clickhouse.com/docs/materialized-view/incremental-materialized-view)
- [Deduplication strategies](https://clickhouse.com/docs/guides/developer/deduplication)
- [Backup and restore](https://clickhouse.com/docs/operations/backup)

문서와 기능 설명은 2026년 12월 19일 KST 공식 자료 확인 시점의 스냅샷이다. 운영 cluster에서는 고정한 ClickHouse release의 문서·setting·release note를 다시 대조해야 한다.
