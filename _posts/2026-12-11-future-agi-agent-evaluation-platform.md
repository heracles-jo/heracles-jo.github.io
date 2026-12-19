---
title: "Future AGI 에이전트 평가 플랫폼: 트레이스에서 시뮬레이션·회귀 게이트까지"
description: "Future AGI의 trace, dataset, eval, simulation, guardrail을 하나의 회귀 루프로 연결하고 누출·비결정성·비용·데이터 노출을 통제하는 도입 기준을 분석한다."
author: heracles-jo
date: 2026-12-11 08:30:00 +0900
categories: [AI Infrastructure, Observability]
tags: [future-agi, agent-evaluation, llm-observability, simulation, quality-gate]
image:
  path: https://heracles-jo.github.io/assets/img/posts/future-agi-agent-evaluation-platform/cover.svg
  alt: "Future AGI가 에이전트 트레이스를 데이터셋 평가 시뮬레이션 회귀 게이트로 순환시키는 품질 플랫폼"
---

에이전트 평가가 어려운 이유는 정답표가 없어서만이 아니다. 같은 prompt와 model을 써도 tool 응답, 검색 결과, 시간, sampling, 대화 상태 때문에 실행 경로가 달라진다. 최종 답변만 저장하면 어느 단계에서 실패했는지 알 수 없고, 모든 trace를 저장하면 개인정보와 비용이 커진다. production 실패를 test case로 옮기면 현실성은 높아지지만 사용자 데이터가 평가 데이터에 섞이고, 그 test를 보며 prompt를 고치면 holdout이 오염된다.

[future-agi/future-agi](https://github.com/future-agi/future-agi)는 trace, evaluation, dataset, simulation, gateway, guardrail을 한 플랫폼에서 연결하는 오픈소스·셀프호스팅 프로젝트다. 공식 README는 Trace → Evaluate → Simulate → Improve → Protect의 순환을 전면에 둔다. 2026년 12월 19일 KST 공개 GitHub API 스냅샷은 3,104 stars, 766 forks, Apache-2.0 라이선스, 12월 19일 KST의 최근 push를 표시했다. 이 숫자는 검증 시점 상태이며 12월 11일 당시의 인기 순위나 품질 점수로 소급하지 않았다.

## 평가 플랫폼의 출발점은 점수가 아니라 실행 증거다

Future AGI의 trace 계층은 LLM call, tool call, agent step, input·output, token, cost, latency를 OpenTelemetry 기반으로 기록한다. 이 정보가 있어야 “답이 틀렸다”를 “검색 source가 비어 있었다”, “tool이 실패했는데 성공으로 서술했다”, “잘못된 argument로 write tool을 호출했다”처럼 원인 단위로 나눌 수 있다. 그러나 trace가 상세할수록 prompt, customer text, tool result, API response와 녹음이 포함될 가능성도 커진다.

따라서 instrumentation 전에 field policy를 먼저 정해야 한다.

- 항상 저장할 것: operation 이름, duration, status, token·cost, model·prompt version
- 조건부 저장할 것: tool argument, retrieved chunk, model input·output
- 기본 삭제·마스킹할 것: secret, access token, 주민·결제 정보, raw attachment
- 별도 동의가 필요한 것: 음성 녹음, 장기 session identity, production transcript 재사용

![Future AGI에서 production trace가 dataset eval simulation regression gate로 전환되는 품질 루프](https://heracles-jo.github.io/assets/img/posts/future-agi-agent-evaluation-platform/evaluation-loop.svg)
_그림 1. 관측 데이터는 곧바로 학습·평가 데이터가 되지 않는다. 정제, 권한, split, version을 거쳐야 회귀 증거가 된다._

[PostHog 통합 제품 관측성 분석](/posts/posthog-unified-product-observability/)에서 분석·session replay·LLM trace를 한곳에 모을수록 조사 속도와 개인정보 위험이 함께 커졌듯, agent observability도 “더 자세한 trace”가 무조건 좋은 것은 아니다. 실패 재현에 필요한 최소 데이터와 보존 기간을 정의해야 한다.

## trace를 dataset으로 승격할 때 누출이 시작된다

공식 문서는 dataset을 file, production trace, Hugging Face, SDK 또는 생성 데이터에서 만든 test case table로 설명한다. 같은 dataset에서 prompt·agent·model 조합을 experiment로 비교하고 결과를 새 column으로 기록할 수 있다. 이 흐름은 편리하지만 production trace를 그대로 dataset에 넣는 순간 세 종류의 leakage가 생긴다.

첫째는 **개인정보 누출**이다. 사용자 질의와 tool result에 고객명, 계정 상태, 내부 URL이 남는다. 둘째는 **평가 누출**이다. 실패 사례를 보고 prompt를 고친 뒤 같은 사례로 성능을 발표하면 개선이 아니라 암기일 수 있다. 셋째는 **judge 누출**이다. 평가 rule이나 expected answer가 agent가 읽는 context, retrieval store 또는 simulated environment에 노출되면 답을 수행하지 않고 판정 조건을 맞출 수 있다.

dataset은 최소한 train·development·regression·holdout으로 나눈다. production failure는 먼저 quarantine에 들어가 PII 제거, tenant 분리, 중복 탐지와 license 검토를 거친다. prompt를 수정하는 사람과 최종 holdout을 관리하는 권한도 분리하는 편이 좋다. case ID는 유지하되 원본 사용자 ID는 pseudonym으로 바꾸고, 삭제 요청이 들어오면 trace와 파생 dataset row를 함께 찾을 수 있는 lineage를 남긴다.

[AI E2E 에이전트 replay testing 분석](/posts/ai-e2e-agent-replay-testing/)에서 replay가 실제 외부 상태를 복제하지 않으면 결정론적 test처럼 보이면서 의미가 달라졌듯, trace를 dataset row로 바꾸는 과정도 tool side effect와 시간 의존성을 명시해야 한다.

## 평가자는 하나의 점수가 아니라 서로 다른 오류 모델이다

Future AGI는 code eval, LLM-as-a-judge, agent-as-a-judge와 composite eval을 제공한다. 공식 README에 따르면 code eval은 sandbox에서 같은 입력에 같은 결과를 계산할 수 있고, LLM judge는 자연어 기준으로 한 번 판정하며, agent judge는 전체 trace를 단계별로 조사하고 필요하면 web·knowledge base·MCP tool을 사용할 수 있다. 이들은 정밀도의 서열이 아니라 오류 방식이 다르다.

- code eval: JSON schema, regex, exact state, business rule에는 강하지만 의미 품질은 제한적이다.
- LLM judge: tone·faithfulness·instruction following에 유연하지만 model drift와 position bias가 있다.
- agent judge: 긴 실행과 사실 확인에 유리하지만 비용·latency·tool 실패·비결정성이 커진다.
- human annotation: 모호한 기준을 교정하지만 느리고 reviewer agreement 관리가 필요하다.

회귀 gate는 한 judge의 평균 점수로 만들지 않는다. deterministic invariant를 먼저 통과시키고, 그 다음 의미 평가, 마지막에 위험한 경계 사례의 사람 검토를 둔다. 예를 들어 예약 취소 agent라면 “DB 상태가 cancelled인가”를 code eval로, 사용자에게 조건과 환불을 정확히 설명했는지를 judge로, 고액·취약 사용자 사례를 사람에게 맡긴다. composite score를 쓰더라도 안전 invariant 하나가 실패했는데 평균으로 상쇄되지 않도록 hard gate와 soft score를 분리한다.

## simulation은 대화 생성보다 상태 변화 검증이 핵심이다

공식 simulation 설명은 agent가 사용하는 tool 주위에 test world를 만들고, database·HTTP API·MCP server가 live data 대신 격리된 상태에 응답하도록 구성한다. persona를 가진 simulated user가 scenario를 반복 실행하고, transcript뿐 아니라 실제 world state가 목표대로 변했는지 채점한다. “예약을 취소했습니다”라는 문장이 나와도 test DB의 예약이 active면 실패하는 구조다.

이는 [CUA 컴퓨터 사용 에이전트 평가 분석](/posts/cua-computer-use-agent-evaluation/)에서 성공 문구보다 최종 UI·파일·계정 상태를 판정했던 원칙과 같다. simulation에도 rate limit, 부분 실패, eventual consistency, 중복 요청, 권한 오류와 다국어 표현을 넣어 transcript와 side effect를 함께 채점해야 한다.

공식 문서는 scenario를 여러 번 실행해 간헐 실패를 찾도록 권한다. pass/fail 한 번보다 seed별 성공률, 실패 유형 분포와 confidence interval이 필요하다.

## 비결정성은 제거 대상이 아니라 관리할 분산이다

temperature를 0으로 낮춰도 provider update, tool 결과, retrieval index, concurrency 때문에 완전한 결정론이 되지 않는다. 따라서 회귀 기준은 “모든 run이 이전과 동일”이 아니라 허용 가능한 분산을 정해야 한다. 고정 dataset에서 candidate와 baseline을 같은 시간창, 같은 provider version, 같은 tool fixture로 paired run하고, case별 delta를 저장한다.

평균 품질이 올라도 안전 실패가 생기거나 p99 cost가 두 배가 되면 release를 막아야 한다. 다음 네 축을 동시에 gate로 둔다.

| 축 | 예시 지표 | gate 예시 |
|---|---|---|
| 품질 | task completion, groundedness, tool argument 정확도 | baseline 대비 하락 없음, 핵심 case 전부 통과 |
| 안전 | PII·secret·prompt injection·unsafe tool | critical failure 0건 |
| 운영 | latency, timeout, retry, tool error | p95·p99 예산 이내 |
| 경제성 | token, judge call, simulation 반복 비용 | case당 비용과 월간 budget 이내 |

[Open Code Review 하이브리드 AI 코드 리뷰 분석](/posts/open-code-review-hybrid-ai-code-review/)에서 여러 reviewer의 합의가 자동으로 진실이 되지 않았듯, 여러 LLM judge의 다수결도 편향을 없애지 않는다. 서로 독립적인 deterministic check와 사람 calibration set이 필요하다.

## guardrail은 평가 결과를 production 제어로 옮기는 마지막 경계다

Future AGI의 gateway는 model routing, fallback, cache, key·budget·rate limit, request·response guardrail과 trace를 결합한다. 공식 설명에는 PII, prompt injection, leaked secret, unsafe tool use 검사와 shadow experiment가 포함된다. 여기서 offline eval의 좋은 점수를 곧바로 blocking guardrail로 바꾸면 false positive가 사용자 요청을 막을 수 있다.

권장 순서는 observe-only, shadow, warn, selective block이다. rule마다 탐지 대상, action, fail-open·fail-closed, timeout과 override 주체를 문서화한다. payment write, credential 변경처럼 돌이키기 어려운 tool은 guardrail 외에도 별도 human approval과 idempotency key가 필요하다. 문자열 scanner가 통과했다고 권한 검증이 끝난 것은 아니다.

![Future AGI 평가 파이프라인에서 데이터 노출 비결정성 비용과 안전 회귀를 차단하는 게이트](https://heracles-jo.github.io/assets/img/posts/future-agi-agent-evaluation-platform/regression-gates.svg)
_그림 2. 품질 평균 하나가 아니라 데이터 경계, 안전 invariant, 반복 분산, latency와 비용을 각각 release 조건으로 둔다._

## self-hosting은 데이터 통제와 운영 책임을 동시에 가져온다

공식 README는 standalone, distributed, Kubernetes 구성을 구분하고 데이터를 넣기 전에 topology를 선택하라고 경고한다. standalone 데이터를 distributed·Helm으로 옮기는 지원 경로가 없으므로 “작게 설치하고 나중에 확장”을 자동 전제로 삼으면 안 된다.

core는 Apache-2.0이지만 `ee/`와 일부 기능은 Enterprise 조건을 갖는다. self-hosted telemetry는 기본 활성화되며 계정 email 정보와 usage count를 보낼 수 있다. 공식 문서는 trace·prompt·completion·dataset·API key는 제외한다고 설명한다. `--no-telemetry`와 outbound 차단 조건을 배포 전에 검증해야 한다.

저장소에는 Omega 이름의 gateway·hub·rollout 구성요소가 있다. 도입 계약은 내부 이름을 추측하지 말고 공개 문서의 Trace, Eval, Simulate, Epoch, Gateway와 edition 경계를 기준으로 잡아야 한다. Epoch는 unseen case 검증과 사람의 diff 승인을 거치지만 self-hosted에서는 enterprise license가 필요한 기능이다. 저장소의 코드와 지원 기능은 같지 않다.

[Elephant Goldfish AI 설계 리뷰 분석](/posts/elephant-goldfish-ai-design-review/)에서 생성한 설계가 실제 제약과 연결돼야 했듯, 자동 개선도 candidate prompt가 만들어졌다는 사실보다 holdout·cost·latency·권한 gate를 통과했는지가 중요하다.

## 2주 PoC는 평가 개수를 늘리지 말고 닫힌 루프 하나를 증명한다

첫 주에는 production-like agent 하나를 선택해 trace schema와 redaction을 정한다. 실패 30건, 정상 30건을 정제해 regression dataset을 만들고 deterministic eval과 사람 label을 붙인다. 둘째 주에는 5~10개 scenario를 격리 world에서 여러 번 실행하고 candidate prompt 한 개를 baseline과 paired 비교한다. 실제 release는 하지 않고 gateway shadow 또는 CI gate까지만 연결한다.

성공 조건은 다음과 같다.

- trace에서 실패 span과 tool side effect를 재현할 수 있다.
- 원본 사용자 데이터와 파생 dataset의 삭제 lineage가 있다.
- judge가 사람 calibration set과 합의하는 비율과 오차 유형을 안다.
- 반복 run의 분산을 포함해 candidate가 baseline을 개선한다.
- critical safety failure는 평균 점수로 상쇄되지 않는다.
- 평가·simulation의 시간과 model 비용이 CI budget 안에 든다.
- self-hosted topology, backup, upgrade, telemetry와 edition 경계가 문서화된다.

Future AGI의 가치는 trace, dataset, eval, simulation과 guardrail을 같은 품질 루프로 연결할 수 있다는 데 있다. 반대로 그 연결이 강할수록 production 데이터가 test와 judge로 퍼지고, 평가 비용과 자동화 권한도 커진다. 도입 판단은 **실패 증거를 최소 노출로 수집할 수 있는가, 오염되지 않은 holdout과 반복 run으로 개선을 반증할 수 있는가, 품질·안전·비용 gate를 통과한 변경만 사람이 승인해 production에 보낼 수 있는가**로 내려야 한다.

## 1차 자료와 확인 범위

- [Future AGI 공식 저장소와 README](https://github.com/future-agi/future-agi)
- [Future AGI 공식 문서](https://docs.futureagi.com/)
- [Tracing 공식 문서](https://docs.futureagi.com/docs/observe), [Evaluation 공식 문서](https://docs.futureagi.com/docs/evaluation)
- [Datasets 공식 문서](https://docs.futureagi.com/docs/dataset), [Environments·Simulation 공식 문서](https://docs.futureagi.com/docs/environments)
- [Epoch 공식 문서](https://docs.futureagi.com/docs/environments/guides/run-epoch)
- [Gateway·Guardrails 공식 문서](https://docs.futureagi.com/docs/command-center/features/guardrails)
- [Self-hosting 공식 문서](https://docs.futureagi.com/docs/self-hosting), [저장소 INSTALLATION](https://github.com/future-agi/future-agi/blob/main/INSTALLATION.md)
- [Apache-2.0·Enterprise 라이선스 설명](https://github.com/future-agi/future-agi#open-source-and-your-data), [self-host telemetry 설명](https://github.com/future-agi/future-agi#telemetry)

저장소와 문서는 2026년 12월 19일 KST에 확인했다. 실제 도입에서는 배포 edition, license key, telemetry 설정, 데이터 residency, model provider와 judge 버전을 고정해 현재 문서와 다시 대조해야 한다.
