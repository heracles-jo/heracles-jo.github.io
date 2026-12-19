---
title: "Grafana Alloy 관측성 수집기: Prometheus Agent·OTel Collector 통합 전환"
description: "Grafana Alloy의 컴포넌트 그래프를 기준으로 Prometheus Agent와 OpenTelemetry Collector를 통합할 때 relabel 의미, backpressure, 멀티테넌시, remote write 장애를 검증하는 방법을 정리한다."
author: heracles-jo
date: 2026-12-09 08:30:00 +0900
categories: [Observability, Cloud Infrastructure]
tags: [grafana-alloy, opentelemetry, prometheus, telemetry-pipeline, observability]
image:
  path: https://heracles-jo.github.io/assets/img/posts/grafana-alloy-observability-pipeline-migration/cover.svg
  alt: "Grafana Alloy 컴포넌트 그래프가 Prometheus와 OpenTelemetry 신호를 수집 변환 버퍼 전송 단계로 연결하는 구조"
---

관측성 수집기를 통합하는 프로젝트는 바이너리 두 개를 하나로 줄이는 작업처럼 보이기 쉽다. 실제 위험은 프로세스 수가 아니라 **데이터가 언제 선택되고, 어떤 라벨이 바뀌며, 어느 지점에서 버퍼링되고, 목적지가 느릴 때 누가 압력을 받는지**가 달라지는 데 있다. 기존 Prometheus Agent와 OpenTelemetry Collector가 각각 정상이어도, 두 설정을 Grafana Alloy 파일 하나로 옮긴 순간 동일한 시계열·로그·트레이스가 생성된다고 보장할 수 없다.

[Grafana Alloy 공식 저장소](https://github.com/grafana/alloy)는 Alloy를 프로그래밍 가능한 파이프라인을 가진 OpenTelemetry Collector 배포판으로 설명한다. Prometheus, OpenTelemetry, Loki, Pyroscope 생태계의 컴포넌트를 함께 구성하고 metrics·logs·traces·profiles를 다룬다. 2026년 12월 19일 KST 검증 시점의 공개 GitHub API 스냅샷은 3,779 stars, 817 forks, Apache-2.0 라이선스, 기본 브랜치 `main`, 12월 19일 KST의 최근 push를 표시했다. 이 수치는 현재 프로젝트 상태를 확인하기 위한 스냅샷일 뿐, 12월 9일의 과거 인기 순위나 안정성 지표로 해석하지 않았다.

## 통합의 단위는 설정 파일이 아니라 컴포넌트 그래프다

Alloy 설정은 위에서 아래로 실행되는 셸 스크립트가 아니다. 각 컴포넌트가 export한 receiver·target·rule을 다른 컴포넌트가 참조하면서 의존 그래프가 만들어진다. 예를 들어 discovery가 target을 내보내고, `discovery.relabel`이 scrape 전에 target label을 정리하며, `prometheus.scrape`가 sample을 만든 뒤, `prometheus.relabel`이 metric label을 다시 처리하고, `prometheus.remote_write`가 WAL을 거쳐 목적지로 보낸다. OTLP 경로에서는 receiver가 processor의 input으로, processor가 exporter의 input으로 연결된다.

![Grafana Alloy에서 Prometheus와 OpenTelemetry 경로가 컴포넌트 그래프로 합쳐지는 구조](https://heracles-jo.github.io/assets/img/posts/grafana-alloy-observability-pipeline-migration/component-graph.svg)
_그림 1. 같은 프로세스 안에 있어도 Prometheus receiver 체인과 OpenTelemetry consumer 체인은 서로 다른 오류·버퍼·재시도 계약을 가진다._

그래프 관점이 중요한 이유는 한 줄의 `forward_to` 변경이 단순한 배선 수정이 아니기 때문이다. fan-out을 추가하면 전송량과 비용이 늘고, 중간 relabel을 우회하면 cardinality와 tenancy label이 바뀐다. 사용하지 않는 export가 생기면 데이터가 흐르지 않으며, 잘못된 참조는 시작 단계에서 잡히더라도 의미상 잘못된 연결은 정상 실행될 수 있다. 따라서 마이그레이션 문서는 “기존 YAML을 Alloy 문법으로 변환했다”가 아니라 다음 표를 가져야 한다.

| 기존 경로 | Alloy 시작 컴포넌트 | 변환·필터 순서 | 내구성 경계 | 최종 목적지 |
|---|---|---|---|---|
| Prometheus scrape | discovery → scrape | target relabel → metric relabel | remote write WAL | metrics backend |
| OTLP metrics | OTLP receiver | memory limiter → batch → transform | exporter queue | OTLP 또는 Prometheus 경로 |
| OTLP traces | OTLP receiver | sampling·resource·batch | exporter queue | trace backend |
| logs | file/OTLP receiver | parse·attributes·filter | Loki 또는 OTLP queue | log backend |

이 표에서 신호 종류마다 drop 지점, retry 주체, queue의 디스크 지속성 여부를 적어야 한다. “Alloy가 알아서 재시도한다”는 문장은 너무 넓다. Prometheus remote write의 WAL과 OTel exporter queue는 같은 보존 계약이 아니다.

## relabel은 이름 정리가 아니라 시계열 정체성 변경이다

Prometheus 계열 전환에서 가장 자주 놓치는 부분은 relabel의 단계다. discovery relabel은 scrape target을 대상으로 하며 `__address__`, `__meta_*`, `job` 같은 target label을 바꾼다. metric relabel은 scrape가 만들어 낸 각 sample의 label set을 대상으로 한다. remote write 내부의 `write_relabel_config`는 목적지로 쓰기 직전에 다시 필터링한다. 정규식과 action 문법이 비슷해도 입력 객체와 실행 시점이 다르다.

공식 `prometheus.relabel` 문서는 rule이 선언 순서대로 적용되고, 어떤 rule도 적용되지 않으면 metric을 그대로 전달하며, relabel 뒤 label이 하나도 남지 않으면 metric이 drop된다고 설명한다. 캐시도 운영 변수다. 기본 bounded LRU가 흐르는 cardinality보다 작으면 thrashing이 생길 수 있고, cardinality를 모를 때는 TTL cache가 working set에 맞춰지는 대안이 된다. 즉 기존 설정의 rule을 복사하는 것만으로는 충분하지 않고 **rule 순서, 입력 cardinality, cache hit와 drop 결과**를 함께 비교해야 한다.

안전한 전환은 대표 target과 sample을 fixture로 만든다. 원본 label set, 각 rule 적용 후 label set, 최종 series fingerprint를 golden test로 저장한다. 특히 다음 항목은 전환 전후 차이를 자동 비교한다.

- `keep`·`drop`이 같은 정규식 경계에서 동일한 sample을 남기는가
- `replace`의 빈 source label과 capture group이 같은 결과를 만드는가
- `labelmap`·`labeldrop`이 내부 label 또는 tenancy label을 예상치 않게 제거하지 않는가
- `honor_labels`, external labels, write relabel의 충돌 우선순위가 유지되는가
- histogram·exemplar·metadata 경로가 별도 규칙 때문에 사라지지 않는가

[Prometheus 3.16 쿼리 비용 업그레이드 분석](/posts/prometheus-316-query-cost-upgrade/)에서 query engine 개선과 cardinality 통제를 분리해 봐야 했듯, 수집기 통합도 backend가 더 많은 series를 처리할 수 있다는 이유로 label 폭증을 허용하면 안 된다. 수집 단계의 정체성 계약이 먼저다.

## backpressure는 메모리 보호와 데이터 보존 사이의 선택이다

OpenTelemetry 경로에서 `otelcol.processor.memory_limiter`는 soft limit를 넘으면 앞단에 오류를 반환하고 데이터를 거부하며, hard limit에서는 garbage collection을 강제한다. Grafana 문서는 receiver 바로 뒤, 다른 processor보다 앞에 배치해 receiver가 재시도하거나 source에 backpressure를 전달하도록 권장한다. 여기서 핵심은 “drop을 방지한다”가 아니라 **재시도 가능한 receiver와 source일 때 손실을 줄일 수 있다**는 조건이다. UDP, 일부 로그 tail, retry를 구현하지 않은 SDK처럼 압력을 되돌릴 곳이 없으면 거부는 곧 손실이 된다.

반대로 제한을 너무 느슨하게 잡으면 batch·transform·export queue가 메모리를 밀어 올리고 프로세스가 OOM으로 종료된다. 너무 타이트하면 정상 burst도 반복 거부해 upstream retry storm을 만든다. 다음 지표를 같은 대시보드에 놓아야 한다.

1. receiver accepted/refused spans·metric points·log records
2. processor dropped records와 memory limiter 동작 횟수
3. exporter queue size·capacity·enqueue failure·send failure
4. process RSS, heap, GC pause와 CPU throttling
5. source SDK의 retry·timeout·dropped telemetry
6. backend 응답 코드와 요청 latency

이 지표 없이 “Alloy 메모리는 안정적”이라고 말하면 프로세스가 upstream에 손실을 떠넘긴 것일 수 있다. [PostHog 통합 제품 관측성 분석](/posts/posthog-unified-product-observability/)에서 한 화면의 편의가 수집 범위와 개인정보 경계를 없애지 못했듯, 한 프로세스로 통합해도 신호별 흐름 제어 계약은 따로 남는다.

## remote write 장애는 WAL이 있다는 이유만으로 안전하지 않다

`prometheus.remote_write`는 다른 컴포넌트에서 받은 metric을 WAL에 기록하고 사용자 지정 endpoint로 전송한다. endpoint마다 queue, timeout, retry, 인증과 write relabel을 설정할 수 있다. WAL은 짧은 backend 장애와 프로세스 재시작에서 중요한 완충 장치지만 무한 보관소가 아니다. 디스크가 차거나, endpoint가 오래 실패하거나, 잘못된 인증이 계속 4xx를 만들거나, 재시도 불가능한 오류로 판정되면 손실 또는 지연이 발생한다.

![Grafana Alloy remote write 장애에서 queue WAL retry와 운영 게이트가 연결되는 흐름](https://heracles-jo.github.io/assets/img/posts/grafana-alloy-observability-pipeline-migration/failure-gates.svg)
_그림 2. remote write 성공률만 보지 말고 WAL 증가율, 가장 오래 대기한 sample, 디스크 여유와 테넌트별 실패를 함께 판정한다._

장애 훈련은 endpoint를 30초 막는 데서 끝내지 않는다. DNS 실패, TLS 만료, 401·403, 429, 5xx, 느린 응답, 부분적인 network partition, 디스크 read-only와 process kill을 나눠 수행한다. 각 경우에 다음을 기록한다.

- 새 sample이 WAL에 들어가는가, queue 앞에서 거부되는가
- 재시도 간격과 shard 수가 backend 복구 직후 과부하를 만드는가
- backlog가 정상 수집 속도보다 빠르게 줄어드는가
- 가장 오래된 sample이 backend 보존·out-of-order 허용 범위를 넘지 않는가
- 재시작 뒤 WAL replay가 중복 또는 gap을 만드는가
- endpoint 하나의 실패가 다른 endpoint와 신호 경로에 영향을 주는가

[Uptime Kuma 셀프호스팅 모니터링 글](/posts/uptime-kuma-self-hosted-monitoring/)에서 모니터 자체의 가용성과 알림 경로를 따로 감시해야 했던 것처럼, Alloy도 대상 시스템만 수집해서는 안 된다. Alloy의 component health, queue, WAL, remote write 실패와 자체 로그를 별도 경로로 감시해야 한다.

## 멀티테넌시는 header 하나가 아니라 격리 계약이다

Grafana Mimir·Loki 계열 backend에서 tenant를 header로 선택하는 배포가 흔하다. 이때 `X-Scope-OrgID` 같은 값을 endpoint에 고정하거나 secret·environment에서 주입할 수 있지만, 한 Alloy 프로세스가 여러 tenant를 처리한다면 동적 라우팅과 credential 경계가 더 어려워진다. 사용자 입력 label을 tenant ID로 그대로 승격하면 spoofing이 가능하고, 여러 tenant가 같은 WAL·queue·filesystem 권한을 공유하면 noisy neighbor와 데이터 혼합 위험이 생긴다.

권장되는 기본선은 tenant별 pipeline 또는 endpoint를 명시적으로 분리하고, 수집 신뢰 경계에서 tenant를 결정하는 것이다. 허용된 namespace·cluster·service account를 tenant mapping table과 대조하고, 외부에서 들어온 유사 label은 제거한 뒤 신뢰할 수 있는 값을 다시 붙인다. endpoint credential, queue·WAL 용량, rate limit, 경보도 tenant별로 보이게 만든다. 중앙 Alloy cluster를 쓴다면 workload 분배가 데이터 격리와 같은 의미가 아님을 문서화해야 한다.

차량·가정처럼 민감한 장기 시계열을 다룬 [TeslaMate 차량 데이터 관측성 분석](/posts/github-trending-teslamate-vehicle-data-observability/)의 원칙도 같다. 저장 위치가 셀프호스팅이라는 사실만으로 접근 경계가 생기지 않는다. 어떤 collector identity가 어떤 tenant endpoint에 쓸 수 있는지가 실제 경계다.

## 전환은 big bang 대신 shadow graph로 검증한다

첫 단계에서는 기존 Agent·Collector를 유지하고 Alloy가 같은 source를 읽되 별도 검증 backend 또는 격리된 tenant로 보낸다. scrape가 중복 부하를 만들 수 있는 target은 service discovery 결과만 비교하거나, 한정된 canary target을 사용한다. OTLP는 gateway에서 traffic 일부를 복제하되 trace ID 중복이 운영 backend를 오염시키지 않게 한다.

| 게이트 | 비교 항목 | 중단 조건 |
|---|---|---|
| 그래프 | component health, 연결되지 않은 export, 시작 오류 | 데이터가 우회하거나 사용되지 않는 컴포넌트 발생 |
| 의미 | target 수, series fingerprint, label·resource attribute diff | tenant·job·instance 정체성 불일치 |
| 양 | samples·spans·logs/sec, drop·refusal | 설명되지 않는 0.1% 이상 지속 손실 |
| 지연 | scrape→backend, span end→query 가능 시간 | 기존 SLO 대비 유의한 악화 |
| 장애 | WAL·queue recovery, retry storm, restart replay | backlog가 회복되지 않거나 디스크 한계 초과 |
| 비용 | CPU·RSS·disk IOPS·network egress | 통합 후 shared bottleneck으로 총비용 증가 |

프로파일링까지 함께 수집하려면 [Magic Trace 프로덕션 프로파일링 글](/posts/github-trending-production-profiling-magic-trace/)에서처럼 수집 오버헤드와 조사 가치를 측정해야 한다. “profiles도 한 에이전트에서 된다”는 기능 표가 항상 켜야 한다는 뜻은 아니다.

전환 완료 조건은 프로세스가 실행되는 것이 아니다. **동일한 입력에서 series와 resource identity가 설명 가능하게 유지되고, backend 장애 때 손실·지연 상한을 측정했으며, tenant가 서로의 credential·queue·데이터에 접근하지 못하고, rollback이 WAL 소유권까지 포함해 검증된 상태**여야 한다. 이 조건이 충족될 때 Alloy는 단순한 수집기 교체가 아니라 Prometheus와 OpenTelemetry 운영 모델을 하나의 검증 가능한 그래프로 통합하는 기반이 된다.

## 1차 자료와 확인 범위

- [Grafana Alloy 공식 저장소와 README](https://github.com/grafana/alloy)
- [Grafana Alloy 공식 문서](https://grafana.com/docs/alloy/latest/)
- [Alloy 컴포넌트 시작 가이드](https://grafana.com/docs/alloy/latest/get-started/components/), [설정 문법](https://grafana.com/docs/alloy/latest/concepts/configuration-syntax/)
- [`prometheus.relabel` 공식 레퍼런스](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.relabel/)
- [`prometheus.remote_write` 공식 레퍼런스](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/)
- [`otelcol.processor.memory_limiter` 공식 레퍼런스](https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.processor.memory_limiter/)
- [Prometheus에서 Alloy로 마이그레이션](https://grafana.com/docs/alloy/latest/set-up/migrate/from-prometheus/), [OpenTelemetry Collector에서 마이그레이션](https://grafana.com/docs/alloy/latest/set-up/migrate/from-otelcol/)
- [OpenTelemetry Collector 공식 문서](https://opentelemetry.io/docs/collector/)

저장소 메타데이터와 문서는 2026년 12월 19일 KST에 확인했다. 실제 전환에서는 고정한 Alloy 버전의 문서, upstream OpenTelemetry Collector 의존 버전, backend의 remote write·tenant 요구사항을 다시 대조해야 한다.
