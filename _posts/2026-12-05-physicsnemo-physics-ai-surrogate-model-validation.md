---
title: "PhysicsNeMo 물리 AI: 시뮬레이션 대체 모델을 프로덕션에 올리는 검증 기준"
description: "PhysicsNeMo로 시뮬레이션 대체 모델을 만들 때 데이터 생성, 보존 법칙, OOD 오차, 분산 재현성과 solver 승인 기준을 운영 관점에서 정리한다."
author: heracles-jo
date: 2026-12-05 08:35:00 +0900
categories: [AI Infrastructure, Data Engineering]
tags: [physicsnemo, physics-ai, scientific-machine-learning, surrogate-model, simulation]
image:
  path: https://heracles-jo.github.io/assets/img/posts/physicsnemo-physics-ai-surrogate-model-validation/cover.svg
  alt: "PhysicsNeMo 대체 모델이 데이터 생성부터 물리 제약과 solver 승인까지 통과하는 검증 구조"
---

고비용 CFD·구조·기상 시뮬레이션을 신경망으로 근사하면 설계 탐색과 예측 속도를 크게 줄일 수 있다. 그러나 평균 오차가 낮은 모델을 곧바로 기존 solver 대신 호출하면 가장 비싼 실패가 숨어든다. 학습 범위를 벗어난 형상과 경계 조건에서 값은 그럴듯하지만 질량·에너지 보존을 깨고, 분산 학습을 다시 실행하면 다른 결과가 나오며, 운영자는 어떤 입력을 원래 solver로 되돌려야 하는지 알지 못한다.

[NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo)는 PyTorch 기반 Physics AI 모델, datapipe, 분산 학습과 예제를 묶은 오픈소스 프레임워크다. 공식 Darcy 예제는 데이터를 즉석 생성하는 FNO 학습과 방정식 residual을 loss에 넣는 physics-informed 방식을 모두 보여 준다. 중요한 점은 프레임워크가 생산 승인까지 대신하지 않는다는 것이다. **PhysicsNeMo는 대체 모델을 만드는 도구이고, solver를 대체해도 되는 영역을 증명하는 일은 사용자 조직의 책임**이다.

이 글의 공개 상태와 릴리스는 2026년 12월 19일 KST에 다시 확인했다. 당시 최신 안정 릴리스는 `v2.3.0`이었고 main 브랜치 변경도 이어지고 있었다. 이는 12월 5일의 정확한 GitHub Trending 순위나 별 증가량을 재현한다는 뜻이 아니다. 역사적 인기 수치 대신 검증 시점의 공식 저장소·문서·릴리스만 근거로 삼는다.

## 첫 모델보다 먼저 시뮬레이션 데이터 계약을 만든다

surrogate 품질은 네트워크보다 입력 공간의 표본 설계에서 먼저 결정된다. 기존 solver 결과를 모아 무작위 train/test split을 하면 같은 형상 계열과 인접한 파라미터가 양쪽에 섞여 실제보다 쉬운 시험이 된다. 데이터 생성 단계에서 아래 축을 명시적으로 분리해야 한다.

- 형상, mesh 해상도와 topology
- 초기·경계 조건, source term과 물성 범위
- 정상·비정상 상태, 시간 간격과 수렴 조건
- solver 버전, tolerance, discretization과 실패 코드
- 단위계, 좌표계, 정규화와 결측 처리

![PhysicsNeMo 학습 데이터를 solver 실행과 품질 메타데이터로 함께 만드는 파이프라인](https://heracles-jo.github.io/assets/img/posts/physicsnemo-physics-ai-surrogate-model-validation/data-pipeline.svg)

한 샘플은 tensor 파일 하나가 아니라 solver 입력, 출력 field, mesh, 잔차 이력, 수렴 여부와 생성 환경을 묶은 기록이어야 한다. 수렴하지 않은 계산을 조용히 제거하면 모델은 어려운 영역이 존재한다는 사실조차 배우지 못한다. 반대로 실패 결과를 정답처럼 섞으면 solver 결함을 학습한다. 실패 샘플은 별도 label로 남겨 **추론 거부 또는 고정밀 solver 재실행 조건**을 만드는 데 써야 한다.

[TimesFM 시계열 기반 모델 글](/posts/github-trending-timesfm-time-series-foundation-model/)에서 시계열 split이 미래 일반화를 대표해야 했듯, 물리 AI도 sample 단위 shuffle보다 geometry·Reynolds 수·부하 범위 같은 물리 축으로 holdout을 구성해야 한다. 데이터 버전에는 생성 코드 SHA, container digest, GPU·CPU 종류, solver 라이선스와 seed까지 연결한다.

## 보존 법칙은 loss 항이 아니라 독립 합격 시험이다

PhysicsNeMo의 physics-informed 예제는 data loss에 PDE residual을 더할 수 있음을 보여 준다. 이것은 좋은 출발점이지만, 학습 loss가 작다는 사실과 배포 결과가 물리적으로 허용된다는 사실은 다르다. residual weight를 조정하면 특정 방정식 항만 잘 맞고 경계 flux나 전체 적분량은 틀릴 수 있다.

운영 검증에서는 최소 세 층을 분리한다.

1. **점별 오차**: field의 L1/L2, 상대 오차, 최대 오차와 공간별 분포
2. **물리 불변량**: 질량·운동량·에너지 balance, 양수성, 대칭성과 경계 조건
3. **업무 지표**: 항력·양력, 압력 강하, hotspot 위치, fatigue proxy처럼 실제 의사결정에 쓰는 값

예를 들어 평균 압력 오차가 작아도 좁은 영역의 peak가 구조 한계를 넘는다면 불합격이다. 보존 오차도 전체 평균 하나로 합치지 말고 inlet/outlet flux, 시간 누적 drift와 worst-case를 따로 본다. 학습 코드와 독립된 검증 구현으로 계산해야 같은 버그가 loss와 평가를 동시에 통과하지 않는다.

[TileLang GPU 커널 검증 글](/posts/tilelang-gpu-kernel-dsl-validation/)에서 빠른 커널을 reference implementation과 수치적으로 대조했듯, surrogate도 원 solver의 일부 case를 golden set으로 고정해야 한다. 속도 향상은 그 대조를 통과한 뒤에만 의미가 있다.

## OOD 오차는 하나의 점수가 아니라 라우팅 정책이다

프로덕션 입력은 학습 분포 안과 밖으로 깔끔히 나뉘지 않는다. 형상은 익숙하지만 물성이 새롭거나, 개별 변수는 범위 안인데 조합이 처음일 수 있다. 따라서 OOD 검증은 단순히 test set을 더 어렵게 만드는 작업이 아니다.

| 시험 구간 | 예시 | 승인 방식 |
|---|---|---|
| interpolation | 학습 범위 안의 새 조합 | 정확도·보존·업무 지표 모두 기준 충족 |
| edge | 경계 근처 물성·부하 | 허용 오차를 더 엄격히 보고 불확실성 calibration 확인 |
| structural OOD | 새 형상·mesh topology | 기본적으로 solver로 라우팅, 별도 검증 전 자동 승인 금지 |
| failure neighborhood | 원 solver가 불안정한 조건 주변 | surrogate 결과도 거부하고 전문가 검토 |

ensemble variance나 calibration score를 붙여도 그것만으로 안전하지 않다. 모델이 모두 같은 편향을 공유하면 자신 있게 틀릴 수 있다. 입력 거리, 물리 residual, 보존 drift와 예측 불확실성을 함께 사용하고, threshold를 넘으면 기존 solver로 되돌리는 **abstain 경로**를 제품 API에 포함해야 한다.

[MicroDuck 로봇 강화학습 운영 글](/posts/microduck-rl-robot-operations/)에서 시뮬레이션 성능과 실제 환경의 안전한 행동을 분리했듯, 여기서도 benchmark 우승과 설계 승인 권한을 분리한다. 사람이 검토할 case, 자동 solver 재실행 case, 즉시 거부 case를 사전에 정하지 않으면 OOD 탐지는 대시보드 경고에 그친다.

### 경계 조건을 일부러 망가뜨리는 실패 훈련

정상 test set만으로는 라우터가 위험 입력을 실제로 거부하는지 알 수 없다. release candidate마다 입력 계약을 의도적으로 위반한 drill corpus를 만든다. 단위를 Pa에서 kPa로 잘못 보낸 case, mesh node 순서를 뒤섞은 case, 학습 최대치보다 5%와 20% 큰 부하, 서로는 정상 범위지만 함께 등장한 적 없는 온도·점도 조합, 경계 면 하나가 누락된 형상을 각각 넣는다. 목표는 surrogate가 억지로 숫자를 반환하는지, validation layer가 호출 전에 차단하는지, fallback solver가 같은 원인을 반복해서 실패하는지를 구분하는 것이다.

합격 기준도 모델 metric이 아니라 운영 결과로 수치화한다. 예를 들어 known-OOD corpus의 99% 이상을 solver 또는 수동 검토로 보내고, 정상 interpolation case의 불필요한 abstain은 3% 이하로 제한한다. 위험 case를 surrogate가 자동 승인하는 false-accept는 0건이어야 하며, fallback 요청의 99.9%가 queue 유실 없이 접수되고 결과·원 입력·모델 버전이 같은 trace ID로 연결돼야 한다. 이 수치는 도메인 위험도에 맞춰 조정하되 평균 오차와 섞지 않는다. 안전 라우팅의 실패 한 건은 정상 case 천 건의 정확도로 상쇄되지 않는다.

drill은 데이터 과학 팀만 수행하지 않는다. solver 운영자는 실패 코드와 재시도 한계를, 제품 팀은 timeout 때 사용자에게 보여 줄 상태를, 도메인 전문가는 자동 승인 가능한 물리 범위를 서명한다. 모델 서비스 계정에는 원본 solver 설정 변경 권한을 주지 않고, fallback queue에 case를 제출할 권한만 준다. 반대로 학습 pipeline은 production 승인 threshold를 임의로 낮출 수 없어야 한다. 모델 제작, 승인 정책 변경, 실제 설계 sign-off를 분리해야 surrogate의 속도가 권한 확대가 되지 않는다.

## 분산 학습 재현성은 모델 파일의 checksum보다 넓다

PhysicsNeMo는 distributed manager와 model/data parallel 구성 요소를 제공한다. 대형 mesh와 기상 모델에는 필수지만 world size, shard 순서, collective와 mixed precision이 바뀌면 동일 seed도 완전히 같은 수렴 경로를 보장하지 않는다. “재현 가능”을 bitwise 동일성으로만 정의하면 현실적이지 않고, 아무 허용 범위도 두지 않으면 감사를 통과할 수 없다.

재학습 계약에는 다음을 고정한다.

- PhysicsNeMo·PyTorch·CUDA·NCCL 버전과 container digest
- 학습 데이터 manifest와 split hash
- seed, world size, topology, batch와 gradient accumulation
- precision, optimizer, scheduler와 checkpoint 주기
- 최종 metric의 허용 구간과 golden case별 편차

두 번의 독립 실행에서 최종 평균만 비교하지 말고 epoch별 loss, 보존 지표, OOD bucket과 solver acceptance 결과를 비교한다. checkpoint는 model weight뿐 아니라 optimizer, scheduler, normalization 통계와 데이터 진행 위치를 포함해야 한다. [NVIDIA ModelOpt 양자화 파이프라인 글](/posts/nvidia-modelopt-llm-quantization-pipeline/)에서 변환 artifact와 calibration dataset을 함께 추적했듯, Physics AI도 weight만 registry에 올려서는 재현할 수 없다.

재학습 승인에는 허용 폭을 미리 적는다. 동일 manifest의 세 번 실행에서 핵심 업무 KPI p95 편차가 2% 이내이고, golden case의 보존 위반 건수가 기준 모델보다 늘지 않으며, OOD false-accept가 한 번도 발생하지 않아야 한다는 식이다. GPU 수나 precision 변경 뒤 이 범위를 벗어나면 단순한 stochastic variation으로 넘기지 않고 새 모델 계열로 재검증한다. 속도 개선 실험과 물리 승인 모델의 계보를 분리하면, 긴급 최적화가 검증된 weight를 조용히 덮어쓰는 일을 막을 수 있다.

## solver 대체 승인은 shadow 실행으로 시작한다

![PhysicsNeMo surrogate가 shadow, 제한 승인, 자동 라우팅을 거쳐 solver 대체 범위를 넓히는 게이트](https://heracles-jo.github.io/assets/img/posts/physicsnemo-physics-ai-surrogate-model-validation/acceptance-gate.svg)

처음부터 solver 호출을 제거하지 않는다. 일정 기간 surrogate와 solver를 함께 실행하고 결과를 비교하는 shadow 단계가 필요하다. 이후 위험이 낮은 설계 공간만 surrogate 결과를 사용하되 표본 일부는 계속 solver로 감사한다.

| 게이트 | 남겨야 할 증거 | 중단 조건 |
|---|---|---|
| 데이터 | 입력 공간 coverage와 solver 수렴 이력 | 중요한 경계 구간이 비어 있음 |
| 물리 | 보존·경계·양수성 위반 분포 | 평균은 맞지만 치명적 worst-case가 반복됨 |
| OOD | bucket별 오차와 abstain 정밀도 | 위험 입력을 in-distribution으로 승인함 |
| 재현성 | 독립 분산 실행의 metric 편차 | 동일 manifest에서 합격/불합격이 뒤집힘 |
| 운영 | shadow mismatch, fallback 성공률, latency | fallback이 느리거나 실패해 결과를 잃음 |
| 승인 | 업무 KPI와 전문가 sign-off | solver 대비 의사결정이 달라짐 |

[Cosmos Physical AI 글](/posts/github-trending-nvidia-cosmos-physical-ai/)이 합성 데이터의 규모보다 현실 검증 루프를 강조했듯, PhysicsNeMo 도입도 빠른 추론 데모보다 **어디까지 원 solver를 대체할 권한이 있는가**를 정의해야 한다. 안전한 결론은 전면 대체가 아니라 범위가 명시된 하이브리드다. 검증된 영역은 surrogate가 처리하고, 경계와 OOD는 원 solver와 전문가에게 보낸다.

도입 경제성도 이 하이브리드 범위에서 계산한다. 전체 solver 실행 시간을 surrogate latency로 나눈 이론적 배속이 아니라, abstain과 정기 감사 재계산을 포함한 실제 GPU·solver 비용, 실패 case 검토 시간, 모델 재학습 주기를 합산한다. 8주 shadow 기간에 승인 가능 영역이 전체 요청의 60%를 넘고, 그 영역에서 의사결정 불일치 0건, 계산 비용 40% 이상 절감처럼 사전 기준을 만족할 때만 자동 사용을 연다. 승인 영역이 좁거나 fallback queue가 병목이면 더 큰 모델을 만들기 전에 데이터 coverage와 사용 사례 자체를 다시 선택한다.

PhysicsNeMo를 프로덕션에 올리는 기준은 모델의 평균 상대 오차가 아니다. 데이터 생성 이력, 보존 법칙, 분포 밖 실패, 분산 재학습 편차와 solver fallback을 한 release 단위로 묶을 수 있어야 한다. 그 증거가 있을 때 surrogate는 계산을 줄이는 제품이 된다. 없다면 빠른 근사치는 설계 결정을 흐리는 또 하나의 미검증 solver일 뿐이다.

## 1차 자료

- [NVIDIA/physicsnemo 공식 저장소](https://github.com/NVIDIA/physicsnemo)
- [PhysicsNeMo 공식 문서](https://docs.nvidia.com/physicsnemo/latest/)
- [Darcy FNO 데이터 기반 예제](https://github.com/NVIDIA/physicsnemo/tree/main/examples/cfd/darcy_fno)
- [Darcy physics-informed 예제](https://github.com/NVIDIA/physicsnemo/tree/main/examples/cfd/darcy_physics_informed)
- [PhysicsNeMo DistributedManager API](https://docs.nvidia.com/physicsnemo/latest/physicsnemo/api/physicsnemo.distributed.html)
- [PhysicsNeMo v2.3.0 릴리스](https://github.com/NVIDIA/physicsnemo/releases/tag/v2.3.0)
