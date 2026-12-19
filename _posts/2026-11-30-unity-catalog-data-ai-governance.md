---
title: "Unity Catalog OSS: 데이터·모델·AI 도구 권한을 한 카탈로그로 묶는 법"
description: "Unity Catalog OSS로 테이블·파일·함수·모델 권한을 통합할 때 엔진 일관성, lineage, 임시 자격증명, 메타데이터 복구를 검증하는 기준을 정리한다."
author: heracles-jo
date: 2026-11-30 12:20:00 +0900
categories: [Data Engineering, Platform Engineering]
tags: [unity-catalog, data-governance, model-registry, lakehouse, access-control]
image:
  path: https://heracles-jo.github.io/assets/img/posts/unity-catalog-data-ai-governance/cover.svg
  alt: "Unity Catalog OSS가 데이터 모델 AI 도구의 권한 메타데이터 자격증명을 연결하는 구조"
---

데이터 플랫폼의 권한이 어려운 이유는 ACL 문법이 부족해서가 아니다. 같은 Iceberg·Delta 테이블을 Spark, Trino, Python, BI, AI 에이전트가 서로 다른 경로로 읽고, 모델 파일과 함수·볼륨은 또 다른 registry와 object storage 정책을 쓰기 때문이다. 카탈로그 화면에서는 접근이 금지돼도 사용자가 장기 S3 키로 저장소를 직접 읽을 수 있다면 거버넌스는 우회된다. **통합 카탈로그의 성패는 자산을 한 목록에 올리는 것이 아니라 모든 실행 엔진이 같은 권한 결정과 자격증명 수명을 따르게 만드는 데 있다.**

[unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog)는 테이블·뷰·볼륨·함수·등록 모델 같은 데이터·AI 자산을 공통 namespace와 API로 관리하려는 오픈소스 카탈로그다. 공식 문서는 REST server, CLI, UI와 Python·Spark·DuckDB·Daft 등 여러 client 통합을 제공하고, cloud storage 접근에 임시 자격증명을 발급하는 credential vending을 설명한다. 열린 API는 엔진 선택권을 넓히지만, 각 connector가 authorization과 temporary credential을 실제로 어떻게 집행하는지는 별도 검증 대상이다.

2026년 12월 19일 KST 확인 시점에 저장소는 4,057 stars, 759 forks, Apache-2.0 라이선스를 표시했고 당일에도 변경이 이어졌다. 최신 정식 릴리스는 12월 10일의 `v0.8.0`이었다. 이 값은 **백필 검증 시점의 공개 스냅샷**이며 2026년 11월 30일 GitHub Trending의 정확한 순위나 당시 수치가 아니다. 저장소 활동은 생태계 신호일 뿐, 권한 일관성이나 복구 가능성을 보증하지 않는다.

## 하나의 namespace와 하나의 정책 집행은 다르다

Unity Catalog는 일반적으로 `catalog.schema.asset` 계층으로 자산을 식별한다. 이 구조는 데이터와 모델을 팀별 폴더에 흩어 두는 것보다 발견성과 책임을 높인다. 그러나 object name이 통일돼도 실행 경로가 갈리면 권한 결과가 달라질 수 있다.

- Spark connector는 catalog API를 통해 metadata와 임시 storage credential을 요청한다.
- Trino·DuckDB·Python client는 지원 기능과 인증 방식이 다를 수 있다.
- BI 도구가 JDBC engine을 통하면 최종 사용자가 아니라 shared service identity로 보일 수 있다.
- AI 도구는 table 외에 model version, function, volume artifact를 함께 읽을 수 있다.
- 관리자가 object storage의 장기 키를 별도 배포하면 catalog의 `DENY`를 우회할 수 있다.

[Apache Ossie의 시맨틱 모델 교환](/posts/apache-ossie-semantic-model-interchange/)이 여러 BI 도구가 같은 지표 의미를 보존하는 문제를 다뤘다면, Unity Catalog는 여러 실행 엔진이 같은 자산 식별자와 접근 정책을 보존해야 하는 문제다. 두 경우 모두 포맷 호환보다 **왕복했을 때 의미와 결정이 같은가**가 중요하다.

<img src="https://heracles-jo.github.io/assets/img/posts/unity-catalog-data-ai-governance/architecture.svg" alt="Unity Catalog의 namespace 권한 정책 임시 자격증명과 여러 데이터 AI 실행 엔진 연결 구조" width="1200" height="760" loading="lazy">
_카탈로그 API, 정책 결정, storage credential 발급, 실제 object access를 한 증거 사슬로 묶어야 한다._

## 권한 행렬은 API 응답이 아니라 엔진별 실제 읽기 결과로 검증한다

도입 전에는 `analyst`, `data-engineer`, `ml-trainer`, `model-server`가 table, volume, function, model version에 할 수 있는 작업을 적고 Spark·Trino·Python·BI에서 실제 실행한다.

| 시나리오 | 기대 결과 | 반드시 확인할 우회 |
|---|---|---|
| analyst가 승인 table 조회 | read 허용, write 거부 | underlying bucket URL 직접 접근 |
| trainer가 model artifact 읽기 | 특정 version만 허용 | volume 전체 listing과 다른 모델 노출 |
| service가 function 실행 | execute만 허용 | 함수 정의·secret·임의 code upload 권한 |
| 외부 사용자가 공유 자산 조회 | 만료된 identity는 즉시 거부 | cache된 token과 장기 cloud key 재사용 |
| owner가 권한 회수 | 새 요청과 재발급 credential 차단 | 이미 발급된 credential의 잔여 TTL |

정책 저장 성공과 query engine의 거부 결과를 분리해서 기록해야 한다. connector의 securable 지원 범위와 metadata cache 때문에 결과가 달라질 수 있으므로 `principal`, `engine`, `asset ID`, `decision`, `credential expiry`, `query ID`를 감사 레코드에 연결한다.

[DrawDB의 스키마 변경 거버넌스](/posts/github-trending-drawdb-database-schema-design-governance/)에서 다이어그램 승인과 실제 migration 결과가 달랐듯, catalog UI의 grant 표도 data plane 집행을 대신하지 않는다. 정책 회귀 테스트는 CI에서 metadata API만 호출하지 말고 짧은 실제 query와 object access를 포함해야 한다.

## credential vending은 장기 키를 없앨 때만 가치가 있다

공식 문서의 핵심 운영 기능 중 하나는 catalog가 cloud storage 접근에 필요한 임시 자격증명을 발급하는 것이다. 이상적인 흐름은 사용자가 장기 S3·GCS·Azure key를 받지 않고, catalog authorization을 통과한 요청에만 좁은 범위와 짧은 TTL의 credential이 발급되는 방식이다.

이때 확인할 항목은 단순히 token이 발급되는지가 아니다.

1. credential scope가 요청한 catalog·schema·table 또는 storage prefix보다 넓지 않은가.
2. read 요청에 delete·list-all 권한이 섞이지 않는가.
3. 권한 회수 뒤 기존 credential이 얼마 동안 남고, 위험한 작업에 더 짧은 TTL을 적용할 수 있는가.
4. server log와 client error에 secret이 노출되지 않는가.
5. catalog server 장애 때 engine이 승인 없이 cached credential로 무기한 동작하지 않는가.
6. cloud IAM role과 catalog grant의 소유자가 달라도 변경 순서를 복구할 수 있는가.

장기 키가 notebook, Airflow, BI 서버에 남아 있다면 credential vending은 새 경로 하나를 추가했을 뿐이다. 기존 key inventory와 사용 로그를 먼저 만들고, catalog 경로로 전환한 workload부터 장기 키를 폐기해야 한다. [Supabase 셀프호스팅 운영](/posts/supabase-self-hosting-operations/)에서 서비스 묶음을 직접 운영하는 순간 secret rotation과 backup 책임이 사용자에게 돌아왔듯, Unity Catalog OSS도 control plane을 소유하는 대신 identity·key·database 운영 책임을 함께 받는다.

## lineage는 자동으로 완성되는 그래프가 아니라 증거의 연결 규칙이다

통합 catalog를 설치해도 lineage가 저절로 완성되지는 않는다. object ID와 metadata, query의 input·output 관계, BI·ML pipeline의 업무 의미는 서로 다른 기능이다. SQL lineage가 있어도 Python UDF, 외부 API, notebook 파일 변환은 빠질 수 있다.

따라서 lineage는 최소 세 층으로 나눠야 한다.

- **물리 lineage**: source table·file, output table·model artifact, snapshot 또는 version
- **실행 lineage**: job·query·run ID, code commit, engine과 connector version, principal
- **의미 lineage**: 지표 정의, feature 의미, model 목적, 품질·승인 상태

[NVIDIA Auto의 ontology 기반 NL-to-SQL 검증](/posts/nvidia-auto-ontology-nl-to-sql-validation/)에서 schema를 안다는 것과 업무 의미를 이해하는 것을 분리했듯, Unity Catalog의 object graph도 의미 계층을 자동으로 증명하지 않는다. 누락된 edge를 허용할지, 어떤 pipeline부터 필수로 수집할지, 재처리와 backfill이 lineage를 덮어쓰지 않는지 정책이 필요하다.

실용적인 성공선은 문제가 생긴 dashboard·모델에서 source snapshot, code commit, principal, credential, job run을 제한된 시간 안에 찾는 것이다. 민감한 이름과 사용자 행동이 audit backend에 과도하게 복제되지 않도록 보존 기간도 분리한다.

## 메타데이터 복구는 object storage 복구와 함께 연습한다

카탈로그 서버가 사라져도 Parquet·Delta·Iceberg 파일이 bucket에 남아 있으니 안전하다고 생각하면 위험하다. 이름, owner, grant, model version alias, function definition, storage credential binding이 유실되면 데이터 파일은 있어도 승인된 방식으로 찾고 사용할 수 없다. 반대로 catalog database만 복원하고 underlying table snapshot이나 object version이 달라지면 metadata가 존재하지 않는 파일을 가리킬 수 있다.

<img src="https://heracles-jo.github.io/assets/img/posts/unity-catalog-data-ai-governance/recovery-workflow.svg" alt="Unity Catalog 권한 검증과 메타데이터 스토리지 자격증명 복구를 단계적으로 연습하는 흐름" width="1200" height="760" loading="lazy">
_복구 목표는 서버 기동이 아니라 동일한 principal이 동일한 자산에 동일한 결정을 받는 상태를 재현하는 것이다._

복구 연습에는 다음 artifact가 필요하다.

- catalog DB backup·schema version과 asset ID·owner·grants export
- model alias, function, volume·table location과 cloud IAM binding
- object snapshot·table metadata, server·connector image와 secret rotation 기록

[OLake의 Iceberg CDC 복구 검증](/posts/olake-iceberg-cdc-replication/)에서 source LSN, state file, Iceberg snapshot을 함께 맞춰야 했듯, Unity Catalog도 catalog backup 시점과 table snapshot·storage policy 시점을 연결해야 한다. `restore completed` 로그보다 대표 persona의 read·write·deny 테스트와 lineage 조회가 복원 전과 같은지 비교한다.

## 3주 PoC는 기능 수보다 일관성과 회수 시간을 본다

첫 주에는 table·volume·model 각 하나와 사용자·서비스 principal을 만들고 namespace·grant·credential 발급을 고정한다. 둘째 주에는 Spark와 다른 engine 하나, Python client에서 같은 허용·거부 결과를 비교한다. 셋째 주에는 grant revoke, catalog server 중단, credential 만료, database restore와 connector upgrade를 주입한다.

| 검증 축 | 측정값 | 중단 조건 |
|---|---|---|
| 엔진 일관성 | 동일 principal·asset·action의 allow/deny diff | connector마다 정책 결과가 달라 원인을 설명할 수 없음 |
| 자격증명 | scope, TTL, revoke 잔여 시간, secret 노출 | table read가 bucket 전체·장기 write 권한으로 확대됨 |
| lineage | source→job→asset→model 추적 시간, 누락 edge | 핵심 산출물의 code·snapshot·principal을 찾지 못함 |
| 감사 | query·grant·credential·object access correlation | control plane 결정과 data plane 접근을 연결할 ID가 없음 |
| 복구 | metadata RPO/RTO, 권한·alias·location 재현 | 파일은 남지만 동일한 정책 상태로 복원할 수 없음 |
| 업그레이드 | server·client·connector version matrix | 일부 engine만 조용히 권한을 우회하거나 기능이 퇴행 |

## 전환 리허설은 이중 경로의 불일치를 먼저 드러낸다

기존 metastore와 장기 cloud key를 한 번에 제거하면 장애 원인을 catalog, connector, IAM 중 어디에서도 빠르게 좁히기 어렵다. 대표 workload를 고른 뒤 일정 기간 기존 경로와 Unity Catalog 경로를 나란히 실행하되, 결과 비교와 쓰기 권한은 엄격히 분리한다. read query는 row count·schema·snapshot ID·checksum 또는 업무 집계를 비교하고, write는 격리된 namespace에서만 재생한다. 두 경로가 같은 production table에 동시에 쓰는 방식은 migration 검증이 아니라 corruption 위험을 만든다.

리허설마다 다음 승인 증거를 한 묶음으로 남긴다.

- 이전 identity와 새 principal의 대응표, owner가 승인한 최소 grant
- engine별 query ID와 catalog decision, 발급 credential의 scope·만료 시각
- 원본과 전환 경로의 table snapshot·model alias·function version 비교
- `DENY`, grant revoke, expired credential, catalog 중단을 주입한 실제 실패 결과
- workload별 cutover 시각, 장기 key 폐기 확인, 되돌릴 조건과 담당자

실패 주입은 정상 query 성공보다 정책의 닫힌 방향을 확인한다. catalog 응답을 지연시키고 connector cache를 남겨 둔 상태에서 revoke가 언제 반영되는지, credential 발급 직후 IAM binding을 제거했을 때 오류가 승인 거부로 분류되는지, audit backend가 중단돼도 접근을 계속 허용할지 정책을 정해야 한다. 특히 control plane 장애 때 무기한 fail-open하는 connector는 가용성을 높이는 대신 회수 불가능한 권한을 만든다.

최종 승인은 “모든 자산 등록”이 아니라 workload 단위로 내린다. 동일 persona의 허용·거부 결과, storage 직접 접근 차단, audit correlation, 복구 리허설을 통과한 workload만 전환하고 나머지는 기존 경로에 둔다. 예외에는 engine·asset·권한 범위, 종료일과 보완 통제를 기록해야 catalog 도입이 새로운 영구 우회 목록을 만들지 않는다.

Unity Catalog OSS는 여러 데이터·AI 엔진이 같은 lakehouse 자산을 쓰고 장기 cloud key를 줄이려는 팀에 맞는다. 단일 engine과 소수 사용자 환경에서는 별도 control plane의 운영비가 더 클 수 있으며, row·column policy와 자동 lineage의 지원 범위는 직접 확인해야 한다.

도입 판단은 세 질문으로 압축된다. **모든 실행 엔진이 같은 principal과 asset에 같은 권한 결정을 내리는가, 임시 자격증명이 실제 storage 우회를 닫는가, metadata·lineage·object snapshot을 함께 복구해 동일한 정책 상태를 재현할 수 있는가.** 이 조건을 테스트로 고정할 때 Unity Catalog는 자산 목록이 아니라 데이터와 AI 도구의 공통 통제면이 된다.

## 1차 자료와 확인 범위

- [Unity Catalog OSS 저장소와 README](https://github.com/unitycatalog/unitycatalog)
- [Unity Catalog 공식 사이트](https://www.unitycatalog.io/)
- [Unity Catalog OSS 문서](https://docs.unitycatalog.io/)
- [서버 인증·권한 문서](https://github.com/unitycatalog/unitycatalog/blob/main/docs/server/auth.md)
- [Credential vending 문서](https://unitycatalog.io/docs/explanation/credential-vending/)
- [Unity Catalog 릴리스](https://github.com/unitycatalog/unitycatalog/releases)
- [최근 커밋](https://github.com/unitycatalog/unitycatalog/commits/main/)

저장소 수치는 2026년 12월 19일 KST 스냅샷이며, 11월 30일의 Trending 순위나 인기도가 아니다.
