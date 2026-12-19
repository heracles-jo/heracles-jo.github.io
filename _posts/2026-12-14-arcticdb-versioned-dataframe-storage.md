---
title: "ArcticDB DataFrame 데이터베이스: 시계열 버전 관리와 재현 가능한 분석"
description: "ArcticDB의 append·update 의미, snapshot, 동시 쓰기, schema 변화와 query 성능을 재현 가능한 시계열 분석 관점에서 검증한다."
author: heracles-jo
date: 2026-12-14 08:10:00 +0900
categories: [Database, Data Engineering]
tags: [arcticdb, dataframe-database, time-series, versioned-data, python]
image:
  path: https://heracles-jo.github.io/assets/img/posts/arcticdb-versioned-dataframe-storage/cover.svg
  alt: "ArcticDB에서 DataFrame 쓰기, 버전, snapshot과 재현 가능한 분석을 연결하는 시계열 저장 구조"
---

시계열 분석의 재현성은 노트북 파일을 보관하는 것으로 완성되지 않는다. 같은 코드가 다음 주에도 실행되더라도 가격 보정, 결측치 수정, 늦게 들어온 체결, schema 변경으로 입력 DataFrame이 달라지면 결과는 다른 실험이다. 반대로 원본 파일을 날짜별로 모두 복사하면 재현은 쉬워 보이지만, 수정 이력과 여러 데이터셋의 일관된 시점을 관리하기 어렵다.

[man-group/ArcticDB](https://github.com/man-group/ArcticDB)는 Pandas DataFrame과 NumPy 데이터를 S3·LMDB 등에 저장하고, symbol 단위 version, append·update, snapshot, time-series query를 제공하는 데이터베이스다. 공식 README는 “Pandas in, Pandas out”, time travel, dynamic schema와 C++ 처리 엔진을 핵심으로 제시한다. 중요한 점은 DataFrame API의 편리함보다 **분석 입력의 버전과 변경 의미를 저장 계층이 명시적으로 드러낸다**는 데 있다.

2026년 12월 19일 KST 확인 시점에 저장소는 약 3천 stars였고 12월 18일까지 변경이 이어졌다. 공식 release 목록에는 `v7.3.0`과 prerelease `v7.4.0+man0`가 함께 보였다. 이 버전 언급은 당시 공개 스냅샷이며 특정 배포의 보증을 뜻하지 않는다.

## `append`와 `update`는 DataFrame 문법이 아니라 데이터 의미다

ArcticDB의 symbol은 독립적으로 version되는 저장 단위다. `write`는 새 상태를 기록하고, `append`는 기존 시계열 뒤에 데이터를 더하며, `update`는 지정된 index 범위의 기존 데이터를 새 데이터로 대체하는 데 사용한다. 세 API 모두 “행을 저장한다”는 점은 같지만 시장 데이터에서 의미는 크게 다르다.

![ArcticDB의 write, append, update가 symbol version과 snapshot으로 연결되는 저장 의미](https://heracles-jo.github.io/assets/img/posts/arcticdb-versioned-dataframe-storage/write-semantics.svg)
_그림 1. API 호출 성공보다 index 범위, 중복, 정렬, 수정 정책이 어떤 새 version을 만들었는지 확인해야 한다._

예를 들어 10시 이후 tick을 `append`하려 했는데 9시 59분의 지연 데이터가 섞였다면 index 정렬과 경계 검증이 필요하다. 공식 API의 `validate_index`는 시간 index의 단조 증가 여부를 확인하는 데 도움을 주지만, 업무상 중복 key나 거래소 correction 의미까지 판단해 주지는 않는다. `update` 역시 전체 row merge로 생각하면 위험하다. 업데이트 범위 안에서 기존 데이터가 어떻게 교체되는지 fixture로 검증하고, 부분 column 수정이 필요한 경우 기대한 null·누락 동작을 명확히 해야 한다.

도입 전에 네 종류의 테스트 데이터를 만든다.

- 정상적으로 뒤에 이어지는 append
- 기존 마지막 timestamp와 겹치는 append
- 과거 구간 correction을 포함한 update
- 중복 timestamp·다중 key·timezone·NaN·nullable dtype가 섞인 데이터

각 호출 전후에 version ID, row count, min/max index, key별 hash와 변경 구간을 기록한다. 분석가가 기대한 “수정”과 저장소가 수행한 범위 교체가 다르면 처리량 측정은 의미가 없다. [Kronos 금융 K-line 모델 글](/posts/kronos-financial-kline-foundation-model/)에서 입력 봉의 시간 정렬과 누수 검증을 강조했듯, 모델 성능보다 먼저 시계열의 수정 정책을 고정해야 한다.

## snapshot은 여러 symbol을 같은 분석 시점으로 묶는다

symbol별 version만으로는 포트폴리오 분석을 완전히 재현하기 어렵다. 가격, corporate action, 환율, factor가 서로 다른 시각에 갱신되기 때문이다. ArcticDB snapshot은 library 안의 여러 symbol version을 사람이 읽을 수 있는 이름으로 함께 참조한다. 공식 튜토리얼도 source data와 derived data를 묶는 용도로 설명한다.

이 기능을 “백업” 하나로 이해하면 부족하다. snapshot은 분석 실행의 입력 manifest에 가깝다. 예를 들어 `research-2026-12-14-close` snapshot에 가격·환율·분류·factor symbol을 묶고, notebook run에는 snapshot 이름, code commit, parameter, environment를 기록한다. 그러면 나중에 최신 데이터를 읽는 대신 당시 version을 다시 읽어 결과를 재생할 수 있다.

snapshot이 업무 transaction을 자동으로 만들지는 않는다. 생성 전 expected symbol과 version을 검증하고 metadata에 batch ID·source watermark·quality result를 남긴다. snapshot 보존 정책도 별도로 정한다.

보존 정책은 snapshot 이름만 보호하는 규칙이어서는 안 된다. snapshot이 참조하는 version, 그 version을 해석할 reader 환경, 파생 데이터의 계산 commit을 하나의 재현 단위로 취급한다. 월별 prune 작업 전에는 보존 대상 snapshot을 임의 추출해 격리된 library로 복원하고, 핵심 query 결과 hash와 row 수를 원본과 비교한다. 삭제 후에만 발견되는 참조 누락은 복구할 수 없으므로 dry-run manifest에 삭제 후보 version과 살아 있는 참조를 함께 출력해야 한다.

## 동시 쓰기의 안전 범위는 symbol 경계에서 갈린다

공식 FAQ는 중앙 서버가 없는 구조에서 일반 transaction을 제공하지 않으며, 서로 다른 symbol에 대한 concurrent writer는 지원하지만 **같은 symbol의 동시 수정은 staging write 같은 명시적 경로를 제외하면 지원하지 않는다**고 설명한다. append나 update가 atomic하다는 말과 여러 writer가 한 symbol을 안전하게 갱신한다는 말은 다르다.

따라서 job orchestration에 symbol별 단일 writer 규칙이 필요하다. 날짜 partition처럼 symbol을 쪼갤 수도 있지만 symbol 수 증가, cross-symbol query와 snapshot 관리 비용이 생긴다. 반대로 모든 종목을 하나의 wide symbol에 넣으면 병렬 ingest가 제한되고 충돌 범위가 커진다. 공식 README가 40만 개 이상의 security 이력을 한 symbol에 저장할 수 있다고 설명하는 것은 capability 예시이지 모든 workload의 권장 partition은 아니다.

staged data를 병렬 적재한 뒤 finalize한다면 다음 장애를 주입한다.

1. 일부 worker만 stage를 완료한 상태에서 coordinator 종료
2. finalize 직전 storage timeout
3. 같은 batch를 재시도해 중복 staged segment 생성
4. writer 두 개가 같은 symbol의 서로 다른 구간을 동시에 commit
5. snapshot 생성과 update가 겹치는 시점

최종 key별 값, incomplete data 정리와 재시도 idempotency를 확인한다. [OLake Iceberg CDC 글](/posts/olake-iceberg-cdc-replication/)처럼 ingestion batch와 symbol version을 같은 ledger에 기록해야 중복과 누락을 찾을 수 있다.

재시도 계약에는 “같은 batch”의 정의가 필요하다. source object hash, logical date, producer revision이 같을 때만 동일 batch로 간주하고, payload가 달라졌는데 batch ID만 같은 경우는 충돌로 격리한다. coordinator가 재기동될 때 staged segment를 무조건 finalize하지 말고 expected worker 집합과 각 segment의 row·index 범위·checksum을 대조한다. 이 증거가 없으면 성공한 재시도가 실제로는 일부 partition을 두 번 반영했는지 판단할 수 없다.

## dynamic schema는 편리하지만 분석 계약을 느슨하게 만든다

공식 FAQ는 dynamic schema가 활성화된 library에서 다른 column set으로 append·update할 수 있고, 숫자 type이 읽을 때 승격될 수 있다고 설명한다. 빠르게 변하는 feature table에는 유용하지만, “schemaless”를 schema가 없다는 뜻으로 받아들이면 안 된다. schema 결정이 write 시점에서 read·분석 시점으로 이동할 뿐이다.

가장 위험한 변화는 성공하는 변화다. 정수 column이 float로 승격되고 null이 생겨도 notebook은 계속 실행될 수 있다. column rename을 drop+add처럼 처리하면 긴 기간의 두 column이 동시에 나타날 수 있다. timezone-aware와 naive datetime, categorical, object 안의 혼합 type, index 이름 변경도 소비자별로 다르게 보일 수 있다.

schema registry를 별도 제품으로 도입하지 않더라도 version마다 다음 fingerprint는 남겨야 한다.

- column 이름·순서·dtype·nullable
- index type, timezone, 정렬과 uniqueness
- 단위와 통화, 조정 여부 같은 semantic metadata
- 필수 column과 허용 가능한 widening 규칙
- producer code·source batch와 첫 적용 version

reader는 최신 schema를 암묵적으로 수용하지 말고 기대 contract와 비교해 fail-fast 또는 명시적 migration을 수행한다. [TimesFM 시계열 파운데이션 모델 글](/posts/github-trending-timesfm-time-series-foundation-model/)처럼 입력 주기와 결측 처리의 차이가 결과를 바꿀 때는 storage schema와 model feature schema를 분리한다.

## query 성능은 최신 version의 부분 읽기로 측정한다

ArcticDB는 date range, column projection과 QueryBuilder 기반 filter·aggregation을 storage 가까이에서 처리하도록 설계됐다. 이론적으로 전체 DataFrame을 Python으로 읽은 뒤 필터링하는 것보다 I/O와 메모리를 줄일 수 있다. 그러나 실제 성능은 row segment 크기, column 수, index 정렬, symbol 분할, object storage latency, version·snapshot 수와 query selectivity에 좌우된다.

![ArcticDB 성능을 ingest, version metadata, predicate, 반환 DataFrame 단계로 나눠 측정하는 벤치마크 구조](https://heracles-jo.github.io/assets/img/posts/arcticdb-versioned-dataframe-storage/query-benchmark.svg)
_그림 2. 평균 read 시간 하나가 아니라 실제 시간 범위·column·filter 분포와 version 운영 비용을 함께 측정한다._

벤치마크는 최소 네 가지 query를 포함한다.

| 질의 | 확인할 병목 | 측정값 |
|---|---|---|
| 최근 1일, 소수 column | range pruning과 작은 결과 | p50·p95, bytes read, peak RSS |
| 장기간, 전체 column | 순차 처리와 network | throughput, decompression CPU |
| 낮은 선택도 filter | predicate pushdown 효과 | scanned/returned rows, wall time |
| 과거 version·snapshot | metadata와 version lookup | lookup latency, 재현 결과 hash |

데이터 생성 직후의 warm cache만 재면 실제 분석과 다르다. cold·warm run을 나누고 현재 저장소와 비교한다. [LZ4 압축 선택 글](/posts/lz4-compression-selection/)에서 codec 단독 속도보다 실제 경로를 재야 했듯, C++ 엔진도 Python 호출, S3, serialization과 Pandas 작업을 포함한 end-to-end 시간으로 판단한다.

corpus 크기도 임의의 1억 행보다 실제 workload에서 역산한다. symbol별 일일 증가량, correction 빈도, 조회 기간과 동시 analyst 수를 운영 로그에서 추출해 대표 구간을 만든다. benchmark 동안 object storage 요청 수와 전송 byte를 함께 기록하면 낮은 latency가 과도한 작은 요청으로 구매 비용을 옮겼는지 알 수 있다. 버전이 누적된 30일·180일 상태를 따로 재생해 metadata 성장에 따른 p95 변화도 확인한다.

## 재현 가능한 분석을 위한 운영 계약

PoC는 “DataFrame 한 번 저장하고 읽기”가 아니라 2~4주의 변경 이력을 축소 재생해야 한다. 대표 symbol에 append, correction update, schema 추가, late data, writer 장애를 순서대로 넣고 매일 snapshot을 만든다. 마지막에는 첫날과 마지막 날의 분석을 모두 재현한다.

| 검증 축 | 통과 증거 | 중단 조건 |
|---|---|---|
| 쓰기 의미 | 경계·중복·update fixture의 version별 diff | append·update 결과를 업무 규칙으로 설명 못함 |
| snapshot | expected symbol/version manifest와 재실행 hash | 이름은 남았지만 일부 입력 version이 불명확 |
| 동시성 | symbol별 writer 정책, stage/finalize 장애 복구 | 같은 symbol 경쟁 쓰기에서 lost update 가능 |
| schema | fingerprint·호환 규칙·reader gate | dtype 승격·column 변화가 조용히 모델 입력을 변경 |
| 성능 | 실제 query 분포의 p95, bytes, memory, cost | 소규모 demo만 빠르고 과거 version·wide query가 불안정 |
| 수명주기 | prune·snapshot retention·restore rehearsal | 공간 절감을 위해 재현에 필요한 version을 삭제 |

[Open Finance Terminal 글](/posts/github-trending-open-finance-terminal/)처럼 금융 분석 도구의 가치는 많은 데이터 소스를 연결하는 데서 끝나지 않는다. 사용자가 본 숫자가 어떤 시점의 어떤 입력에서 나왔는지 추적할 수 있어야 한다.

ArcticDB는 DataFrame 사용성을 유지하면서 version과 snapshot을 분석의 1급 개념으로 만든다. 이는 CSV 파일명에 날짜를 붙이는 방식보다 강한 기반이다. 그러나 append·update 의미, 같은 symbol의 writer 직렬화, dynamic schema의 소비자 계약을 운영자가 명확히 하지 않으면 version이 많아져도 재현성은 생기지 않는다.

최종 판단 기준은 세 가지다. **변경 API가 업무상 correction과 late data 의미를 정확히 표현하는가. 여러 symbol의 version을 snapshot과 실행 manifest로 다시 조립할 수 있는가. 동시 쓰기·schema 변화·실제 query 분포에서 성능과 정확도를 함께 지키는가.** 이 조건을 통과하면 ArcticDB는 빠른 DataFrame 저장소를 넘어 분석 결과의 시간축을 보존하는 데이터베이스가 된다.

## 1차 자료와 확인 범위

- [ArcticDB 공식 저장소와 README](https://github.com/man-group/ArcticDB)
- [공식 문서와 시작 예제](https://docs.arcticdb.io/)
- [Library API: write·append·update·snapshot·QueryBuilder](https://docs.arcticdb.io/latest/api/library)
- [Snapshots 튜토리얼](https://docs.arcticdb.io/latest/tutorials/snapshots)
- [FAQ: dynamic schema·concurrent writers·versioning](https://docs.arcticdb.io/latest/faq)
- [공식 releases](https://github.com/man-group/ArcticDB/releases)

저장소 상태와 release 표기는 2026년 12월 19일 KST 공개 GitHub API·공식 문서 확인 시점의 스냅샷이다. 실제 도입에서는 사용하는 Python wheel, storage backend와 해당 버전 문서를 함께 고정해야 한다.
