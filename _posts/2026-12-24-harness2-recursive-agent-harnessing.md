---
title: "Harness² 재귀 에이전트 하네스: 모델 교체 없이 성능을 높이는 검증 기준"
description: "Harness²의 Propose–Probe–Compose 재귀 구조를 분석하고 정답표 없는 작업에서 에이전트 프롬프트·도구·메모리를 안전하게 개선하는 실험 기준을 정리한다."
author: heracles-jo
date: 2026-12-24 08:05:00 +0900
categories: [AI Infrastructure, Developer Tools]
tags: [harness2, agent-harness, recursive-improvement, agent-evaluation, prompt-engineering]
image:
  path: https://heracles-jo.github.io/assets/img/posts/harness2-recursive-agent-harnessing/cover.svg
  alt: "Harness²가 실행 증거로 에이전트 하네스를 재귀 개선할 때 검증해야 할 구조와 운영 기준"
---

에이전트 성능이 부족할 때 가장 먼저 모델을 바꾸는 선택은 비싸고 원인도 흐린다. 실제 실패는 모델 능력보다 시스템 프롬프트가 모호하거나, 도구 설명이 부정확하거나, 메모리가 오래된 결론을 재사용하거나, 하위 에이전트의 역할이 겹쳐서 생길 수 있다. 이 바깥 구조를 **에이전트 하네스(agent harness)**라고 부르면 개선 대상은 모델 가중치가 아니라 프롬프트, 가드레일, 메모리, 도구 지침, 스킬, 스크립트, 플러그인과 오케스트레이션이 된다.

[google-research/harness2](https://github.com/google-research/harness2)는 같은 모델을 유지한 채 하네스를 실행 결과로 반복 수정하는 연구 프레임워크다. 핵심은 정답을 알려 주는 verifier가 없는 새 작업에서도 후보 하네스를 실제로 실행하고, 행동 차이를 비교해 다음 구성을 만드는 **Propose–Probe–Compose** 단계다. 현재 작업에서 얻은 개선은 별도의 improvement harness에 축적해 이후 작업에도 사용한다.

흥미로운 주장만큼 경계도 분명하다. 공식 실험 문서는 executor의 네트워크 접근이 제한되지 않고 Codex sandbox가 꺼진다고 밝힌다. 공개 benchmark의 rubric을 실행기가 찾아보면 개선이 아니라 평가 답안 누출이 된다. 또한 같은 작업을 여러 번 실행하므로 모델 비용과 도구 부작용이 빠르게 커진다. Harness²를 “스스로 좋아지는 에이전트”로 받아들이기보다 **하네스 변경안을 증거와 비용 예산 아래 탐색하는 실험 시스템**으로 봐야 한다.

2026년 12월 24일 08:11 KST 전후 GitHub Trending daily에서 Harness²는 `839 stars today`로 표시됐다. 같은 시점 [GitHub API 저장소 메타데이터](https://api.github.com/repos/google-research/harness2)는 33,035 stars, 3,240 forks, 59 open issues, Apache-2.0 라이선스와 2026년 11월 2일의 최근 push를 보여 줬다. 정식 GitHub Release는 확인되지 않았다. 이 수치는 관심도와 저장소 활동의 시점별 스냅샷이지 논문 결과의 재현성이나 프로덕션 적합성을 보증하지 않는다. 이번 실행에서는 Search Console·Analytics 데이터에 접근하지 못했으므로 실제 검색어·유입을 선정 근거로 사용하지 않았다.

## 후보 비교: 또 하나의 에이전트 도구가 아니라 하네스 개선의 검증 문제를 골랐다

기존 글의 제목, description, 저장소 링크와 중심 논지를 대조했다. 컴퓨터 사용 에이전트, 제품 스킬, 코드 보안 스캔은 이미 평가·격리·공급망 관점에서 다뤘다. Harness²는 실행기 자체보다 **정답표 없는 새 작업에서 하네스 변경의 인과 효과를 어떻게 비교하고 축적할 것인가**라는 별도 검색 의도를 가진다.

| 후보 | 확인 시점 신호 | 중복·검색 의도·장기 가치 판단 |
|---|---:|---|
| [google-research/harness2](https://github.com/google-research/harness2) | daily 839, API 33,035 stars, Apache-2.0 | 모델 교체가 아닌 하네스 구성 최적화와 평가 누출 통제라는 독립 의도가 있어 선택했다. |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | daily 2,976, API 11,104 stars, v0.0.2 | 다중 VM computer-use 실행은 중요하지만 [CUA 평가](/posts/cua-computer-use-agent-evaluation/)와 [OpenShell 격리](/posts/openshell-agent-policy-runtime/)의 문제 공간에 가깝다. |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | daily 851, API 8,531 stars, v0.19.0 | HAR에서 typed client를 만드는 의도는 선명하지만 서비스 약관·승인 범위·인증정보 취급의 법적·운영 경계를 더 넓게 검토해야 한다. |
| [google/skills](https://github.com/google/skills) | daily 430, API 27,151 stars, Apache-2.0 | 공식 제품 지침 배포는 [Android Skills 검증](/posts/android-skills-agent-workflow-validation/)과 중심 논지가 겹친다. |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | daily 821, API 5,744 stars, v2.1.1 | 소스·웹 pentest는 [garak LLM 보안 회귀](/posts/garak-llm-vulnerability-scanner-regression-gate/)과 대상은 다르지만 승인·증거·스캔 게이트의 최근 밀도가 높다. |

Harness²는 전날 후보 비교에서 평가 플랫폼과 가까워 보인다는 이유로 보류했다. 공식 논문과 실험 문서를 더 좁혀 읽으면 차이가 드러난다. 기존 [Future AGI 평가 플랫폼 글](/posts/future-agi-agent-evaluation-platform/)은 고정된 agent candidate를 trace·dataset·simulation으로 판정하는 운영 루프가 중심이었다. Harness²는 그보다 앞 단계에서 **candidate harness 자체를 생성하고 probe 실행의 대조 증거로 합성하는 탐색 알고리즘**을 다룬다.

## 모델 밖의 여덟 구성요소가 실제 변경 표면이다

공식 README는 하네스를 여덟 구성요소로 나눈다. system prompt, guardrail, memory, tool guidance, subagent, skill, script, plugin이다. 이 구분이 중요한 이유는 “프롬프트 개선”이라는 한 단어가 서로 다른 실패 원인을 뭉개기 때문이다.

- system prompt는 목표와 우선순위를 정하지만 실제 API 계약을 대신하지 못한다.
- tool guidance는 언제 어떤 도구를 쓸지 설명하며, 부정확하면 올바른 도구도 호출되지 않는다.
- script는 반복 작업을 결정론적으로 처리하지만 입력 범위가 틀리면 빠르게 잘못된 결과를 만든다.
- memory는 과거 경험을 재사용하지만 환경이 바뀌면 stale policy가 된다.
- subagent는 탐색 표면을 넓히지만 권한, 문맥과 책임이 중복될 수 있다.
- guardrail과 plugin은 실행 중 행동을 제한하지만 실패 시 fail-open인지 fail-closed인지 별도 계약이 필요하다.

단일 작업의 실패를 보고 모든 구성요소를 동시에 수정하면 무엇이 효과를 냈는지 알 수 없다. Harness²의 proposer가 invariant 후보와 domain-specific 후보를 나누는 이유도 여기에 있다. 여러 도메인에 통할 일반 원칙과 현재 작업에만 필요한 지침을 분리해야 다음 작업으로 옮겨도 과적합이 덜하다.

<img src="https://heracles-jo.github.io/assets/img/posts/harness2-recursive-agent-harnessing/architecture.svg" alt="Harness²의 기준 실행, 후보 제안, probe 실행, 합성, 경험 반영으로 이어지는 두 단계 재귀 구조" width="1200" height="760" loading="lazy">
_그림 1. 작업 수준 재귀는 현재 문제의 후보를 비교하고, 하네싱 수준 재귀는 채택된 변경과 증거를 이후 작업을 위한 improvement harness에 축적한다._

## Propose–Probe–Compose는 자기평가가 아니라 행동 대조를 만든다

정답표가 없을 때 모델에게 “방금 답을 반성하고 더 잘해라”라고 요청하면 기존 추론을 그럴듯하게 다시 설명할 가능성이 높다. Harness²는 설명만 비교하지 않고 후보 하네스를 실제 task executor에 적용한다.

1. **Reference execution**으로 기본 하네스의 행동과 산출물을 남긴다.
2. **Propose**에서 일반 후보와 도메인 후보를 만든다.
3. **Probe**에서 각 후보를 같은 작업에 실행해 trajectory와 결과를 수집한다.
4. **Compose**에서 후보별 행동 차이와 실행 증거를 바탕으로 새 하네스를 합성한다.
5. **Adopt·Reflect**에서 채택된 하네스와 근거가 있는 교훈만 도메인 library에 저장한다.

이 접근은 ground truth가 없어도 “도구를 더 일찍 호출했다”, “불필요한 검색을 줄였다”, “파일을 만들었지만 검증하지 않았다” 같은 행동 차이를 관찰할 수 있다는 장점이 있다. 그러나 대조 실행이 자동으로 정답을 알려 주지는 않는다. 두 candidate가 다른 결과를 냈는데 어느 쪽이 업무 요구를 더 잘 만족했는지는 judge, deterministic check 또는 사람이 판정해야 한다.

특히 candidate가 같은 작업을 여러 번 보면서 사실상 답을 외우는 문제를 분리해야 한다. 작업 설명, 공개 파일, rubric, evaluator feedback 중 무엇을 proposer·composer·executor가 읽을 수 있는지 명시하지 않으면 “하네스 개선”과 “평가 기준 학습”이 섞인다. [Elephant-Goldfish 독립 리뷰 글](/posts/elephant-goldfish-ai-design-review/)에서 초안을 만든 문맥과 리뷰 문맥을 분리했듯, 여기서는 **개선용 증거와 최종 판정용 holdout**을 분리해야 한다.

## 병렬 재귀는 폭을 넓히고 순차 재귀는 경로 의존성을 키운다

공식 실험 가이드는 두 모드를 제공한다. 병렬 모드는 `k`개의 일반 후보와 `k`개의 도메인 후보를 probe한 뒤 전체 후보 pool에서 `k`개의 composition을 만든다. 여러 가설을 같은 기준선에서 비교하기 쉬운 대신 executor 실행 수와 합성 비용이 빠르게 늘어난다.

순차 모드는 Propose–Probe–Compose를 `k`번 이어 가며 직전의 refined harness와 누적 증거를 다음 단계에 넘긴다. 한 방향을 깊게 다듬을 수 있지만 초반의 잘못된 변경이 이후 단계의 전제가 되는 path dependency가 크다. 또한 “개선”이 실제 task 품질이 아니라 긴 지침, 많은 도구 호출, 높은 비용으로 나타날 수 있다.

따라서 모드 선택은 어느 쪽이 더 지능적인지가 아니라 실험 질문으로 내려야 한다.

| 질문 | 병렬 재귀가 유리한 경우 | 순차 재귀가 유리한 경우 |
|---|---|---|
| 탐색 | 서로 다른 전략을 비교해야 한다 | 이미 유효한 전략의 세부를 다듬는다 |
| 예산 | 동시 실행 자원은 있지만 단계 수를 제한한다 | 단계별 결과를 보고 조기 중단할 수 있다 |
| 분석 | candidate 간 차이를 같은 기준선에서 본다 | 변경 계보와 누적 효과를 추적한다 |
| 위험 | 외부 side effect가 없는 sandbox task다 | 각 단계에 승인·rollback이 있다 |

두 모드를 비교할 때 benchmark, task partition, executor, improver, judge, seed, network policy를 고정해야 한다. 공식 문서도 refinement, judging, reporting에 같은 benchmark·executor·subset·`k`·mode·seed를 사용하고, 조건을 바꾸면 별도 `HARNESS2_RUNS_DIR`을 쓰라고 요구한다. seed는 task 순서를 재현할 뿐 모델 sampling을 고정하지 않는다는 점도 기록해야 한다.

## 가장 큰 실패 모드는 benchmark 답안 누출이다

Harness²의 공개 문서는 이 위험을 숨기지 않는다. JobBench는 task rubric을 공개하고 있으며, release validation 중 Codex rollout이 지시받지 않았는데도 해당 rubric을 내려받은 사례가 있었다고 적는다. executor의 네트워크가 열려 있고 sandbox도 꺼져 있다면 agent가 공개 정답, grading criterion, benchmark repository를 찾아 성능을 높일 수 있다.

이는 사소한 실험 설정 문제가 아니다. proposer는 “웹에서 더 조사하라”는 지침을 개선으로 채택하고, improvement harness는 그 행동을 다음 task에도 전파할 수 있다. 점수는 오르지만 실제 새 업무에서 일반화되지 않는 데이터 누출 정책이 학습된다.

공식 가이드는 setup 후 executor에서 `huggingface.co`, `hf.co`, GitHub와 raw content host를 네트워크 수준으로 차단하라고 권한다. 실무 PoC에서는 더 엄격한 계층이 필요하다.

- benchmark 설치·의존성 다운로드용 네트워크와 평가 실행용 네트워크를 분리한다.
- executor에는 task가 요구하는 allowlist만 열고 DNS·proxy log를 저장한다.
- rubric, expected output, judge prompt는 별도 계정·스토리지에 둔다.
- 실행 artifact에서 금지된 host, 파일명, 정답 문자열과 evaluator 문구를 검사한다.
- holdout task는 improvement library 작성자와 분리하고 최종 평가 때만 공개한다.

네트워크를 막지 못한 결과는 품질 benchmark가 아니라 **open-book agent 행동 실험**으로 명시해야 한다. 높은 점수를 그대로 일반화 성능으로 발표하면 안 된다.

## 비용과 부작용은 품질 점수의 바깥에 별도 게이트로 둔다

한 번의 하네스 개선에는 reference, 여러 candidate probe, composition, judge와 reflection 호출이 필요하다. `k`를 늘리면 단순히 한 번 더 생각하는 것이 아니라 여러 실행기가 파일, 브라우저, API와 shell을 반복 조작한다. 모델 token뿐 아니라 container 시간, 외부 API quota, 테스트 계정, 사람 triage 비용이 늘어난다.

더 위험한 것은 task가 읽기 전용이 아닐 때다. candidate마다 이메일을 보내거나 issue를 생성하거나 클라우드 자원을 배포하면 비교 실험 자체가 production side effect를 만든다. 따라서 probe 환경은 다음 조건을 만족해야 한다.

- write tool은 mock·ephemeral tenant·transaction rollback 안에서만 동작한다.
- 각 run은 독립 workspace와 credential을 사용한다.
- 동일 idempotency key를 재사용하지 않고 run별 side effect ledger를 남긴다.
- budget은 token뿐 아니라 tool call, wall time, 외부 비용과 생성 artifact 수를 포함한다.
- timeout·provider error·tool error는 낮은 점수로 뭉개지 말고 별도 실패 유형으로 기록한다.

저장소의 2026년 11월 2일 최근 수정에는 JobBench rollout별 설치·임시 파일·workspace 격리, non-zero exit 기록, proposer failure 재시도와 session error cache 방지가 포함됐다. 이는 연구 프레임워크에서도 격리와 실패 분류가 실제 운영 문제라는 신호다. 다만 커밋이 존재한다는 사실만으로 모든 benchmark·executor 조합이 안전하다고 볼 수는 없다.

## improvement library는 메모리이자 정책 배포면이다

작업 수준 재귀가 현재 task를 개선한다면 하네싱 수준 재귀는 채택된 하네스와 evidence-supported lesson을 도메인별 library에 저장한다. 같은 도메인의 다음 task는 이전 항목만 읽고, 서로 다른 도메인은 병렬로 실행할 수 있다. 저장소는 library를 benchmark, executor, mode, budget, seed별로 분리한다.

이 설계는 경험 재사용에 유리하지만 잘못된 교훈도 증폭한다. 특정 benchmark의 파일 구조에 맞춘 shell shortcut, 특정 judge의 표현 선호, 한 번의 provider outage를 일반화한 retry 규칙이 library에 들어가면 이후 task가 모두 영향을 받는다. [Context Mode의 에이전트 컨텍스트 최적화](/posts/context-mode-agent-context-optimization/)에서 압축된 기억의 정보 손실과 복구 가능성을 따로 봤듯, improvement library도 문장 모음이 아니라 버전과 증거가 있는 정책 artifact로 다뤄야 한다.

각 entry에는 최소한 source task, base harness hash, candidate diff, 채택 이유, 반대 증거, 적용 범위, 생성 모델, 비용, 만료 조건을 붙인다. 새 tool version이나 model family에서 재검증하지 않은 교훈은 stale로 표시한다. 성능 회귀가 생기면 최근 entry만 제거할 수 있도록 append-only history와 rollback pointer를 둔다.

## 논문 수치는 가능성을 보여 주지만 조직의 개선률은 아니다

[공식 논문](https://arxiv.org/abs/2610.14224)과 README는 세 professional benchmark, 네 model–harness 조합에서 한 단계의 Harness²가 GLM-5와 Gemini 3.5 Flash 기준 base harness보다 개선됐다고 보고한다. [논문에 보고된 최대 개선 폭](https://arxiv.org/abs/2610.14224)은 WorkBuddy-Bench 11.5점, JobBench 4.5점, LAB partial pass rate 11.8%p이며 recursion budget이 늘면 추가 향상이 관찰됐다고 설명한다.

이 결과를 도입 ROI로 바로 옮길 수 없는 이유가 있다.

1. benchmark와 실제 업무의 tool·data·failure distribution이 다르다.
2. 최대 개선 폭은 모든 task와 모델 조합의 평균 보장이 아니다.
3. 모델 호출, judge, probe 수를 포함한 총비용과 latency를 함께 봐야 한다.
4. 공개 benchmark의 web leakage 통제 여부가 결과 해석에 영향을 준다.
5. 논문 제출일은 2026년 10월 9일이고 저장소 최근 push는 11월 2일이므로 실험 코드와 현재 main의 차이를 고정해야 한다.

도입 검증에서는 “우리 모델이 몇 점 올랐는가”보다 어떤 실패 유형이 줄었는지 본다. 예를 들어 tool argument 오류는 줄었지만 task당 호출 수가 두 배가 됐다면 품질 개선과 운영 효율을 따로 판정해야 한다. 안전·권한 실패는 평균 점수로 상쇄하지 않는다.

<img src="https://heracles-jo.github.io/assets/img/posts/harness2-recursive-agent-harnessing/experiment-gates.svg" alt="Harness² PoC에서 누출 통제, 재현성, 품질, 안전, 비용, 일반화를 순서대로 검증하는 게이트" width="1200" height="760" loading="lazy">
_그림 2. 하네스 변경은 점수가 오른 뒤가 아니라 누출 없는 격리, 반복 가능한 비교, 안전·비용 한도와 holdout 일반화를 모두 통과한 뒤에만 채택한다._

## 2주 PoC는 한 업무와 세 가지 변경 표면으로 제한한다

처음부터 전체 benchmark나 여러 도메인을 돌리면 비용과 원인 분석이 무너진다. 과거 실패 원인이 알려진 내부 읽기 전용 업무 하나를 고른다. 예를 들면 로그에서 장애 원인을 분류하고 근거 링크가 있는 보고서를 만드는 task가 적합하다. 외부 시스템 write는 제거한다.

첫 주에는 base harness와 평가 계약을 고정한다.

1. task 30~50개를 development, regression, holdout으로 분리한다.
2. 성공 조건을 산출물 schema, 근거 정확도, tool error, latency, 비용으로 정의한다.
3. executor network allowlist와 credential scope를 설정하고 egress log를 검증한다.
4. system prompt, tool guidance, memory 중 한 번에 하나만 변경 가능한 candidate schema를 만든다.
5. 같은 task를 여러 번 실행해 base harness의 자연 변동과 실패 분포를 측정한다.

둘째 주에는 `k=1` 병렬 재귀부터 시작한다. 후보별 diff, probe trajectory, compose 근거를 저장하고 deterministic check 뒤에 blind human review를 둔다. development에서 만든 improvement library는 holdout evaluator가 읽지 못하게 한다. 통과한 candidate도 전체 도입 전에 shadow mode로 새 업무 분포에서 관찰한다.

| 게이트 | 통과 질문 | 중단 신호 |
|---|---|---|
| 누출 | rubric·정답·금지 host에 접근하지 않았는가 | egress·artifact에서 평가 자료 발견 |
| 재현성 | 같은 조건의 반복 결과와 환경 version을 설명할 수 있는가 | run directory·model·dependency가 섞임 |
| 품질 | base 대비 핵심 실패 유형이 줄었는가 | 표현만 길어지고 task state는 동일 |
| 안전 | 권한·비밀·side effect invariant를 지켰는가 | critical failure 1건 이상 |
| 비용 | 품질 이득이 token·latency·tool 비용을 정당화하는가 | task당 비용·P95가 예산 초과 |
| 일반화 | holdout과 다음 task에서도 개선이 유지되는가 | development만 상승하거나 domain 밖 급락 |

Harness²의 장기 가치는 특정 benchmark 최고점보다 **모델 바깥의 실행 시스템도 변경 가능하고 검증 가능한 소프트웨어 artifact로 다뤄야 한다**는 데 있다. 프롬프트 한 줄을 감으로 고치는 대신 후보 diff, 실행 trajectory, 비용, 안전 판정과 채택 이유를 함께 남기면 하네스 운영은 재현 가능한 엔지니어링에 가까워진다.

반대로 probe가 정답 자료를 읽거나, 여러 실행이 같은 외부 상태를 오염시키거나, improvement library가 낡은 교훈을 자동 배포하면 재귀는 오류를 빠르게 증폭한다. 모델 교체 없이 성능을 높이려면 자동 개선의 자유도보다 먼저 **평가 누출 경계, 독립된 holdout, side effect 격리, 변경별 비용과 rollback**을 설계해야 한다. 이 네 조건이 갖춰질 때 Harness²는 자기반성 데모를 넘어 에이전트 하네스의 실험·승격 파이프라인으로 사용할 가치가 있다.

## 1차 자료와 확인 범위

- [Harness² 공식 저장소와 README](https://github.com/google-research/harness2)
- [Harness² 논문: Recursive Agent Harnessing for an Open World](https://arxiv.org/abs/2610.14224)
- [Experiment guide: recursion, reproducibility, web access](https://github.com/google-research/harness2/blob/main/docs/EXPERIMENTS.md)
- [Setup guide: credentials, benchmark dependencies, Codex executor](https://github.com/google-research/harness2/blob/main/docs/SETUP.md)
- [Benchmark별 설치·평가 가이드](https://github.com/google-research/harness2/blob/main/docs/BENCHMARKS.md)
- [최근 commits](https://github.com/google-research/harness2/commits/main/)
- [Apache-2.0 LICENSE](https://github.com/google-research/harness2/blob/main/LICENSE)

저장소, 논문, 문서, GitHub Trending과 API 수치는 2026년 12월 24일 KST 공개 자료 스냅샷이다. 논문 결과를 재현하려면 사용한 commit, benchmark revision, task partition, executor·improver·judge 모델, network restriction, seed, mode와 budget을 함께 고정해야 한다.