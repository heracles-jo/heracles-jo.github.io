---
title: "OR-Tools CP-SAT 스케줄링: 최적해를 믿기 위한 회귀 검증"
description: "OR-Tools CP-SAT로 배차·작업 일정을 풀 때 모델 의미, solver 상태, 독립 검산, 버전·파라미터 회귀를 분리해 운영 가능한 최적화 게이트를 설계한다."
author: heracles-jo
date: 2026-12-27 07:55:00 +0900
categories: [Software Engineering, Data Engineering]
tags: [or-tools, cp-sat, constraint-programming, scheduling, optimization]
image:
  path: https://heracles-jo.github.io/assets/img/posts/or-tools-cp-sat-scheduling-validation/cover.svg
  alt: "OR-Tools CP-SAT 스케줄링 결과를 독립 검산과 회귀 테스트로 검증하는 구조"
---

최적화 solver가 `OPTIMAL`을 반환하면 의사결정도 최적이라고 생각하기 쉽다. 그러나 운영 환경에서 이 문자열은 세 가지를 한꺼번에 증명하지 않는다. 입력 데이터가 현실을 정확히 표현했는지, 모델의 제약과 목적함수가 업무 의도와 같은지, 사용한 solver 버전과 파라미터가 그 모델에서 올바르게 동작했는지는 각각 별도 문제다.

[google/or-tools](https://github.com/google/or-tools)는 제약 프로그래밍, 선형·정수 최적화, 배차, 그래프 알고리즘을 제공하는 Google의 오픈소스 조합 최적화 도구 모음이다. 그중 CP-SAT는 정수 변수와 논리·선형·스케줄링 제약을 결합해 교대 근무, 생산 일정, 작업 할당, bin packing 같은 문제를 푼다. Python·C#·Java wrapper를 제공하지만 핵심 구현은 C++다.

2026년 12월 27일 08:02 KST 전후 GitHub Trending daily에서 OR-Tools는 `247 stars today`로 표시됐다. 같은 시점 [GitHub API 저장소 메타데이터](https://api.github.com/repos/google/or-tools)는 15,274 stars, 2,673 forks, 열린 issue와 PR을 합친 137개, Apache-2.0 라이선스, 12월 24일까지 이어진 push 활동을 보여 줬다. 최신 정식 릴리스는 2026년 1월 12일의 `v9.15`이며 CP-SAT의 scheduling cut·메모리 관리, `no_overlap_2d`, precedence 처리 개선을 포함한다. 이 수치는 관심도와 활동의 스냅샷이지 계산 정확도나 특정 모델의 적합성 보증이 아니다. 이번 실행에서는 Search Console·Analytics 실제 데이터에 접근하지 못했으므로 선정 근거로 사용하지 않았다.

## 후보 비교: 생성형 UI보다 오래 남는 최적화 검증 문제

오늘 후보는 AI 뉴스 수집, 디자인 skill, 생성형 UI, Gemini demo 재현과 코드 실행 action에 집중돼 있었다. 기존 215개 글의 제목·description·저장소·중심 논지를 비교하면 Horizon과 Demolab은 이미 최근 후보에서 중복 의도가 확인됐고, ASTRYX와 agent-ready UI는 디자인 시스템·웹 검증 클러스터와 가까웠다. OR-Tools는 이 블로그에서 아직 비어 있는 **결정론적 최적화 결과를 운영 의사결정으로 승격하는 검증**이라는 검색 의도를 만든다.

| 후보 | 확인 시점 신호 | 중복·검색 의도·장기 가치 판단 |
|---|---:|---|
| [google/or-tools](https://github.com/google/or-tools) | daily 247, API 15,274 stars, Apache-2.0, `v9.15` | 배차·스케줄링 모델의 정확성과 solver 회귀 검증은 장기적인 운영 문제라 선택했다. |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | daily 1,295, API 19,533 stars, MIT, `v2.0.0` | AI 뉴스 레이더는 WorldMonitor와 last30days의 수집·신선도·출처 검증 의도와 가깝다. |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | daily 1,280, API 172,935 stars, MIT | 디자인 지침 skill은 Modern Web Guidance와 아키텍처 다이어그램 자동화 글의 품질 게이트와 겹친다. |
| [thesysdev/openui](https://github.com/thesysdev/openui) | daily 910, API 26,753 stars, MIT | 생성형 UI 표준은 AG-UI·OpenBot·Topcoat의 UI runtime 계약과 인접해 별도 프로토콜 비교가 필요하다. |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | daily 736, API 10,754 stars, Apache-2.0 | demo 재현 skill은 Android Skills와 agent instruction 공급망의 중심 질문을 반복한다. |

## CP-SAT 모델은 일정표가 아니라 가능한 세계의 경계다

공식 job shop 예제는 작업 순서와 기계 점유를 두 종류의 제약으로 표현한다. 한 작업의 이전 공정이 끝나야 다음 공정이 시작되는 precedence, 같은 기계에서 두 작업이 겹치지 못하게 하는 `NoOverlap`이 핵심이다. 각 작업은 start·duration·end를 가진 interval이고, 목적함수는 모든 작업이 끝나는 makespan을 줄인다.

실제 공장이나 콜센터에서는 이보다 훨씬 복잡하다. 선택 가능한 설비, 교대조별 숙련도, 유지보수, 휴식, 준비 시간, 납기 위약금, 초과 근무, 고객 우선순위와 취소 가능 작업이 섞인다. CP-SAT의 optional interval, cumulative capacity, enforcement literal은 이런 규칙을 표현할 수 있지만, 표현할 수 있다는 사실과 제대로 표현했다는 사실은 다르다.

공식 문서가 강조하듯 CP-SAT는 정수 위에서 동작한다. 30분을 `0.5`시간으로 넣는 대신 분 단위 정수로 바꿔야 한다. 이때 시간 단위를 너무 크게 잡으면 10분 단위 작업을 표현하지 못하고, 너무 잘게 잡으면 변수 domain과 horizon이 불필요하게 커진다. 비용도 원화·달러·가중치를 섞어 임의 배율로 정수화하면 우선순위가 달라질 수 있다. 단위 변환은 전처리 편의가 아니라 모델 계약의 일부다.

<img src="https://heracles-jo.github.io/assets/img/posts/or-tools-cp-sat-scheduling-validation/architecture.svg" alt="업무 데이터와 정책에서 CP-SAT 모델, solver 실행, 독립 검산, 승인된 일정으로 이어지는 최적화 아키텍처" width="1200" height="760" loading="lazy">
_그림 1. solver는 모델 안에서 답을 찾는다. 모델 밖의 데이터 의미와 결과의 업무 유효성은 별도 validator와 승인 계층이 책임져야 한다._

이 구조에서 최소 네 개의 artifact를 남겨야 한다.

1. **입력 snapshot**: 주문·작업·자원·calendar의 원본 버전과 정규화 결과
2. **모델 manifest**: OR-Tools 버전, constraint count, domain, horizon, 목적함수 항과 가중치
3. **solver run**: status, objective, bound, wall time, 파라미터, seed, worker 수와 로그
4. **검산 결과**: 모든 hard constraint 재계산, 업무 KPI, baseline 대비 차이와 승인자

[ArcticDB의 versioned DataFrame 분석](/posts/arcticdb-versioned-dataframe-storage/)에서 snapshot을 코드와 함께 재현 단위로 묶었듯, 최적화도 “같은 CSV를 보관했다”로 충분하지 않다. 전처리 규칙과 calendar, 모델 builder commit, solver wheel hash가 달라지면 같은 원본에서도 다른 문제를 푼다.

## `OPTIMAL`, `FEASIBLE`, `INFEASIBLE`, `UNKNOWN`은 서로 다른 운영 상태다

CP-SAT의 공식 상태는 단순 성공·실패가 아니다. `OPTIMAL`은 모델 안에서 최적 feasible solution을 찾았다는 뜻이고, `FEASIBLE`은 해를 찾았지만 최적성은 증명하지 못했다는 뜻이다. `INFEASIBLE`은 주어진 모델에 해가 없음을 증명했고, `MODEL_INVALID`는 모델 검증에 실패했다. 시간·메모리·사용자 제한 때문에 결론을 내지 못하면 `UNKNOWN`이 된다.

따라서 API가 일정 배열 하나만 반환하게 만들면 안 된다. status와 solution을 분리하고 다음 정책을 명시한다.

- `OPTIMAL`: 독립 제약 검산과 업무 KPI 검사 뒤 자동 또는 사람 승인
- `FEASIBLE`: objective gap과 마감 시간에 따라 제한적으로 사용하며 baseline보다 나쁜지 비교
- `INFEASIBLE`: 직전 일정을 재사용하지 말고 원인 후보를 설명하는 진단 경로로 전환
- `UNKNOWN`: “해 없음”으로 번역하지 않고 안전한 휴리스틱·수동 계획으로 fallback
- `MODEL_INVALID`: 입력을 수정해 재시도하기 전에 builder와 schema 결함으로 격리

`FEASIBLE` 일정이 현장에서는 충분할 수 있다. 배차를 3초 안에 만들어야 한다면 30분 동안 최적성을 증명하는 것보다 차량 수와 지연 SLA를 만족하는 좋은 해가 낫다. 반대로 인력 규정이나 안전 간격을 soft constraint로 잘못 낮춘 일정은 objective가 좋아도 사용할 수 없다. hard·soft 구분이 solver 성능보다 먼저다.

## 작은 반례가 보여 주는 것은 “OR-Tools를 쓰지 말라”가 아니다

12월 24~25일 공개 issue에는 `v9.15` 또는 당시 main에서 작은 scheduling 모델이 잘못된 optimum이나 `INFEASIBLE`을 반환한다는 재현 보고가 연이어 올라왔다. 하나는 duplicate optional interval과 presolve 조합, 하나는 alternative duration을 가진 `NoOverlap`, 다른 하나는 variable size optional interval과 cumulative overload checker를 다룬다. 보고자는 버전·파라미터·최소 Python 예제와 더 나은 feasible solution을 제시했고, 이 글을 작성한 시점에는 issue가 열려 있었다.

이 보고만으로 OR-Tools 전체나 CP-SAT 일반이 부정확하다고 결론 내릴 수는 없다. 공개 issue는 maintainer의 최종 판정이나 수정 릴리스가 아니며, 일부는 특정 모델 패턴과 parameter path에 국한된다. 오히려 중요한 교훈은 성숙한 solver도 presolve, propagation, cut, optional interval처럼 복잡한 상호작용에서 회귀할 수 있다는 사실이다. production 팀은 `OPTIMAL` 문자열을 독립 검산 없이 권위로 받아들이지 않아야 한다.

[Jolt Physics의 결정론·롤백 검증](/posts/jolt-physics-determinism-rollback-validation/)에서 엔진 업그레이드를 scene replay와 상태 hash로 확인했듯, solver도 실제 문제 corpus를 재생해야 한다. 단위 테스트 몇 개와 예제 실행 성공은 데이터 분포, optional task, 긴 horizon, 희소 calendar, 동률 목적함수에서의 동작을 보증하지 않는다.

## 독립 검산기는 solver를 다시 구현하지 않아도 된다

결과 validator의 목적은 최적성을 다시 증명하는 것이 아니라, 반환된 일정이 hard constraint와 업무 계약을 만족하는지 값싼 방식으로 확인하는 것이다. 각 작업의 start·end·duration 관계, precedence, 설비별 interval overlap, cumulative capacity, calendar, 필수 작업 존재 여부를 일반 코드로 재계산할 수 있다.

예를 들어 설비별 작업을 start로 정렬하면 overlap은 선형 scan으로 찾을 수 있다. capacity는 모든 시작·종료 event를 정렬해 누적 demand가 한도를 넘는지 확인한다. precedence는 task graph edge마다 predecessor end와 successor start를 비교한다. optional 작업은 presence literal과 결과 row 수를 함께 대조한다. validator가 solver 내부 propagation을 이해할 필요는 없다.

다만 독립성은 중요하다. 모델 builder와 validator가 같은 helper 함수, 같은 잘못된 시간대 변환, 같은 calendar join을 공유하면 동일한 결함을 두 번 통과시킨다. validator는 가능한 한 단순한 자료구조와 별도 코드 경로를 사용하고, 원본 업무 ID를 기준으로 검사해야 한다.

목적함수도 재계산한다. solver가 반환한 objective와 결과 일정에서 다시 계산한 지연·초과 근무·차량 수·미배정 비용이 같은지 비교한다. 그다음 현재 production heuristic의 KPI와 나란히 둔다. 수학적으로 좋은 해가 실제 이동시간, 작업 전환, 현장 고정 규칙을 빠뜨려 baseline보다 나쁠 수 있기 때문이다.

## 버전 업그레이드는 성능 시험이 아니라 의미 보존 시험이다

OR-Tools 릴리스 노트는 solver 성능과 새 기능뿐 아니라 dependency, wrapper API, 알려진 문제를 함께 기록한다. `v9.15`도 Python 3.14, routing, CP-SAT, MathOpt, 선형 solver 변경과 wrapper known issue를 포함한다. wheel만 올린 뒤 평균 solve time이 줄었다고 배포하면 모델 의미 변화와 상태 판정 회귀를 놓칠 수 있다.

회귀 corpus는 세 층으로 만든다.

- **완전 탐색 가능한 소형 문제**: 작은 직원·작업 수에서 모든 배치를 열거해 optimum과 feasible set을 대조
- **production 축소 문제**: 실제 incident와 경계 조건을 익명화·축소한 모델
- **대형 대표 문제**: 최적값을 몰라도 feasibility, bound, KPI와 시간·메모리 분포를 비교할 문제

소형 문제에는 metamorphic test가 특히 유용하다. 작업 이름만 바꾸기, 동일한 유휴 자원 추가, 목적함수에 상수 더하기, 시간축을 같은 배율로 확대하기처럼 답의 관계가 예측 가능한 변환을 적용한다. 변환 전후 feasible 여부나 objective 관계가 깨지면 사람이 미리 optimum을 작성하지 않아도 회귀를 찾을 수 있다.

[Open Code Review의 결정론적 검사와 LLM 판단 분리](/posts/open-code-review-hybrid-ai-code-review/)처럼 여기서도 자동화 역할을 나눈다. validator는 hard constraint 위반을 차단하고, diff report는 어떤 작업이 이동했는지 설명하며, 사람은 납기·노무·고객 영향처럼 수식에 완전히 담기 어려운 변경을 승인한다.

<img src="https://heracles-jo.github.io/assets/img/posts/or-tools-cp-sat-scheduling-validation/verification-gates.svg" alt="OR-Tools CP-SAT 모델을 스키마, 소형 정답, 독립 검산, 버전 비교, 카나리 단계로 승격하는 검증 게이트" width="1200" height="760" loading="lazy">
_그림 2. 새 solver 버전은 benchmark 점수만으로 승격하지 않는다. model validity, 정확한 소형 정답, production corpus의 의미 보존, shadow 결과를 차례로 통과해야 한다._

## CP-SAT가 맞지 않는 문제도 먼저 구분한다

CP-SAT는 불연속 선택, 논리 조건, 순서, interval과 정수 비용이 많은 문제에 강하다. 그러나 모든 최적화 문제를 CP-SAT로 옮길 이유는 없다.

| 문제 형태 | 우선 검토할 도구 | 판단 기준 |
|---|---|---|
| 작업 순서·선택·교대·설비 충돌 | CP-SAT | optional interval과 논리 제약이 핵심이고 정수화가 자연스러운가 |
| 연속량 중심 LP·MIP | MathOpt·MPSolver | 연속 변수, dual, 상용·오픈 solver 교체가 중요한가 |
| 차량 경로·시간창·용량 | Routing solver 또는 CP-SAT | 경로 전용 local search와 복잡한 교차 제약 중 무엇이 주된가 |
| 수 밀리초 내 반복 계획 | 규칙·휴리스틱·사전 계산 | exact/near-optimal 탐색 비용보다 응답 SLA가 중요한가 |
| 수요·가격 예측 | 통계·ML 모델 | 미래 값을 예측하는 문제와 제약 아래 결정을 고르는 문제를 분리했는가 |

[Kronos 금융 시계열 모델 검증](/posts/kronos-financial-kline-foundation-model/)에서 예측 출력과 주문 권한을 분리했듯, 수요예측 모델과 최적화 solver도 다른 계층이다. 예측은 미래 수요의 불확실성을 만들고, solver는 주어진 scenario와 제약에서 결정을 고른다. 단일 point forecast만 넣으면 solver가 아무리 정확해도 불확실성은 사라진 척할 뿐이다. 여러 scenario, safety stock, chance constraint에 준하는 보수 규칙이나 재계획 주기를 함께 설계해야 한다.

## 2주 PoC에서 확인할 것은 “최적화율”보다 실패 경계다

첫 주에는 production 자동 배치를 목표로 하지 않는다. 현재 수동·휴리스틱 계획을 baseline으로 두고 동일한 과거 입력을 shadow mode로 재생한다.

1. **단위와 schema 고정**: timezone, duration, cost scale, calendar, 필수·선택 작업의 null 규칙을 문서화한다.
2. **소형 oracle 작성**: 완전 탐색 가능한 모델 50~100개를 생성해 optimum과 status를 버전별 비교한다.
3. **독립 validator 구현**: overlap, capacity, precedence, presence, calendar와 objective를 solver 밖에서 재계산한다.
4. **infeasible 진단**: 제약 묶음을 단계적으로 켜거나 assumption을 사용해 충돌 원인을 운영자가 이해할 수 있게 만든다.
5. **시간 제한 시험**: 1초·10초·60초에서 feasible 획득률, objective gap, p95 메모리와 timeout 상태를 기록한다.
6. **파라미터 matrix**: worker 수, seed와 선택한 search parameter를 바꿔 status·objective·일정 안정성을 비교한다.
7. **버전 differential**: 현재 고정 버전과 후보 버전에서 같은 serialized model을 풀고 결과·bound·로그를 보존한다.
8. **업무 KPI 검산**: 지연, 초과 근무, 이동, 변경량과 미배정 작업을 기존 계획과 비교한다.
9. **shadow 재계획**: 실시간 입력 변경과 취소를 넣되 실제 dispatch 권한은 주지 않는다.
10. **rollback 연습**: 새 버전이나 모델 가중치 변경 뒤 오류가 발견되면 이전 artifact와 일정 생성 경로로 되돌린다.

승격 조건은 명확해야 한다. hard constraint 위반은 0건이어야 한다. 소형 oracle의 optimum·status 불일치는 없어야 하고, production corpus에서 `INFEASIBLE`·`UNKNOWN` 비율이 설명 없이 증가해서는 안 된다. baseline보다 KPI가 좋아도 일정 변경량이 현장이 감당할 수 없거나, 같은 입력에서 버전·worker 설정에 따라 계획이 과도하게 흔들리면 자동 dispatch를 미룬다.

OR-Tools의 가치는 복잡한 조합 문제를 코드로 표현하고 검증 가능한 해를 찾는 데 있다. 하지만 solver를 의사결정 권위로 만들면 모델 누락과 버전 회귀가 한 줄의 `OPTIMAL` 뒤에 숨는다. 운영 가능한 최적화는 더 보수적이다. 입력과 모델을 버전으로 남기고, 상태를 구분하며, 결과를 독립적으로 검산하고, 작은 정답과 실제 corpus로 업그레이드를 반증한다.

좋은 최적화 시스템은 항상 가장 낮은 objective를 내는 시스템이 아니다. **잘못된 문제를 빠르게 푸는 것을 막고, 답이 불확실할 때 그 사실을 드러내며, 사람이 결과를 다시 설명하고 되돌릴 수 있는 시스템**이다.

## 1차 자료와 확인 범위

- [OR-Tools 공식 저장소와 README](https://github.com/google/or-tools)
- [CP-SAT 공식 가이드와 상태 정의](https://developers.google.com/optimization/cp/cp_solver)
- [Job shop scheduling 공식 예제](https://developers.google.com/optimization/scheduling/job_shop)
- [CP-SAT scheduling interval·constraint 문서](https://github.com/google/or-tools/blob/main/ortools/sat/docs/scheduling.md)
- [OR-Tools v9.15 릴리스 노트와 known issues](https://github.com/google/or-tools/releases/tag/v9.15)
- [duplicate optional interval presolve 재현 issue #5850](https://github.com/google/or-tools/issues/5850)
- [alternative duration `NoOverlap` 재현 issue #5854](https://github.com/google/or-tools/issues/5854)
- [variable-size cumulative 재현 issue #5855](https://github.com/google/or-tools/issues/5855)
- [Apache-2.0 LICENSE](https://github.com/google/or-tools/blob/main/LICENSE)

GitHub Trending·API·issue 상태와 저장소 활동은 2026년 12월 27일 08:02 KST 전후 공개 자료의 스냅샷이다. 열린 issue의 재현 보고는 maintainer의 최종 판정이나 수정 릴리스가 아니다. 실제 배포에서는 사용하는 OR-Tools 패키지 버전, wrapper, solver parameter와 자신의 serialized model corpus를 함께 고정해 검증해야 한다.
