---
title: "Google GNM 3D 인체 모델: 얼굴 복원·OpenXR 검증 기준"
description: "Google GNM의 파라메트릭 3D 얼굴 모델과 단안 이미지 복원 파이프라인을 분석하고 정확도·표현 편향·개인정보·OpenXR 승격 기준을 정리한다."
author: heracles-jo
date: 2026-12-20 08:10:00 +0900
categories: [AI Infrastructure, Media Engineering]
tags: [google-gnm, parametric-human-model, computer-vision, facial-animation, openxr]
image:
  path: https://heracles-jo.github.io/assets/img/posts/google-gnm-parametric-human-head-model/cover.svg
  alt: "Google GNM이 단안 얼굴 이미지에서 랜드마크와 파라메트릭 3D 머리를 복원해 OpenXR 아바타로 전달되는 구조"
---

사진 한 장에서 3D 얼굴을 복원하는 데모는 그럴듯한 결과만 보여 주면 성공처럼 보인다. 프로덕션에서는 질문이 달라진다. 같은 사람의 여러 사진에서 identity 계수가 안정적인가, 표정과 머리 자세가 서로 섞이지 않는가, 눈·치아·혀처럼 바깥 피부보다 어려운 구조가 애니메이션 중 깨지지 않는가, 결과를 OpenXR 캐릭터에 넘겼을 때 시간축 떨림과 인구집단별 오차를 설명할 수 있는가.

[google/GNM](https://github.com/google/GNM)은 이 문제를 **파라메트릭 3D 머리 모델과 이미지·영상 perception stack을 한 생태계로 연결**해 다룬다. 2026년 12월 20일 08:22 KST 전후 GitHub Trending daily에서 `329 stars today`로 표시됐고, GitHub API 확인 시점에는 약 2.9k stars, 280 forks, Apache-2.0 라이선스와 2026년 12월 19일의 활발한 테스트·rig 변경 커밋이 확인됐다. 수치는 스냅샷이며 모델 품질이나 상용 적합성을 보증하지 않는다.

## 후보 비교: 새 검색 의도가 남는 주제를 골랐다

| 후보 | 확인 시점 신호 | 중복·검색 의도 판단 |
|---|---:|---|
| [Google GNM](https://github.com/google/GNM) | daily 329 stars today, GNM Prediction 신규 공개 | 파라메트릭 인체 모델·단안 3D 얼굴 복원·OpenXR 검증은 기존 3D 자산 글과 입력·판정 기준이 다르다. |
| [Cinetic](https://github.com/Leonxlnx/cinetic) | daily 1,319 stars today | 코드 기반 launch film은 이미 다룬 [HTML 비디오 렌더링 파이프라인](/posts/github-trending-hyperframes-html-video-rendering-pipeline/)과 중심 의도가 가깝다. |
| [Anarlog](https://github.com/fastrepl/anarlog) | daily 598 stars today, v2.0.20 릴리스 | 로컬 회의 기록·SQLite·BYOK는 기존 로컬 음성·회의 지식 파이프라인과 중복 위험이 높다. |
| [Knolo Core](https://github.com/HiveForensics-AI/knolo-core) | daily 12 stars today, Apache-2.0 | 검증 가능한 Knowledge Image는 흥미롭지만 에이전트 메모리·지식 패키징 클러스터와 인접하고 공개 이슈 신호가 혼잡하다. |
| [ds4](https://github.com/antirez/ds4) | daily 95 stars today, 약 24.8k stars | GPU·RAM·SSD를 잇는 로컬 추론은 [llama-swap 모델 수명주기](/posts/llama-swap-local-model-lifecycle/)와 저VRAM 추론 글의 독자 문제에 가깝다. |

GNM의 검색 의도는 “3D 모델을 잘 만드는 도구”보다 좁고 명확하다. **얼굴 영상에서 재사용 가능한 3D identity·expression·pose를 어떻게 추정하고, 아바타나 XR runtime에 넘기기 전에 무엇을 검증할 것인가**다. 단순 Trending 소개보다 컴퓨터 비전, 디지털 휴먼, facial animation 팀이 반복해서 마주치는 운영 판단에 답하기 좋다.

## GNM은 생성 모델 하나가 아니라 네 단계 계약이다

GNM Head는 머리·얼굴·목뿐 아니라 안구, 치아, 혀를 포함하는 통계적 3D 모델이다. identity 253개, expression 383개 계수와 관절 회전·이동을 분리하며 NumPy, JAX, PyTorch, TensorFlow backend를 지원한다. GNM Prediction은 이 모델 위에 네 구성요소를 얹는다.

1. **GLR**이 얼굴 영역에서 729개 2D 랜드마크와 점별 불확실성을 예측한다.
2. **GMR**이 identity, expression, pose의 초기값을 직접 회귀한다.
3. **JAX Fitter**가 랜드마크 재투영, prior, 해부학 제약, 충돌 penalty와 시간축 smoothness로 결과를 보정한다.
4. **OpenXR Mapper**가 383차원 표정 계수를 68개 OpenXR blendshape로 변환한다.

<img src="https://heracles-jo.github.io/assets/img/posts/google-gnm-parametric-human-head-model/architecture.svg" alt="입력 이미지와 영상이 GLR 랜드마크 GMR 초기 추정 JAX Fitter를 거쳐 GNM Head와 OpenXR blendshape로 변환되는 아키텍처" width="1200" height="760" loading="lazy">
_그림 1. direct regression을 최종 답으로 쓰지 않고 landmark·불확실성·해부학 제약·시간축 최적화를 연결해야 결과를 반증할 수 있다._

이 분리는 운영상 중요하다. 최종 mesh가 틀렸을 때 detector가 얼굴을 잘못 잘랐는지, landmark가 가려진 입을 오인했는지, GMR 초기값이 local minimum을 만들었는지, fitter의 prior가 강했는지 구분할 수 있기 때문이다. 반대로 end-to-end 출력만 저장하면 “보기에 어색하다”는 결과는 남아도 어느 단계가 실패했는지 설명하기 어렵다.

## 같은 사람을 같은 identity로 복원하는지가 첫 번째 품질 기준이다

GNM Prediction은 단일 사진, 동일 인물의 여러 사진, 독립 이미지 batch, 단일 인물 영상 시나리오를 구분한다. 특히 여러 사진과 영상에서는 identity를 공유하고 expression·pose를 프레임별로 푼다. 이 설계가 실제 계약대로 작동하는지 검증해야 한다.

PoC corpus에는 정면뿐 아니라 측면, 고개 숙임, 안경, 수염, 긴 머리, 강한 그림자, 부분 가림, 입 벌림, 눈 감김과 빠른 표정 변화를 포함한다. 같은 사람의 세션·카메라·조명별 identity coefficient 분산을 측정하고, 표정 변화가 identity로 새는지 확인한다. 다른 사람끼리는 identity가 충분히 구분되면서도 피부색·조명·카메라 노출만으로 거리가 과도하게 벌어지지 않아야 한다.

평가는 render의 시각적 유사도만으로 끝내지 않는다. 2D landmark reprojection, 3D scan이 있는 subset의 표면 거리, 눈꺼풀·치아·혀의 self-intersection, temporal jitter, lost-track 뒤 재획득 시간, camera intrinsics 오차에 대한 민감도를 함께 본다. [Spirula Studio의 3D Gaussian Splatting 파이프라인](/posts/spirula-studio-gaussian-splatting-pipeline/)이 장면 재구성과 메시 변환을 분리했듯, GNM도 **영상에서 그럴듯하게 보이는 것**과 **일관된 파라미터를 복원하는 것**을 별도 지표로 다뤄야 한다.

## 1.6GB 모델과 33MB 모델은 같은 SLA가 아니다

공식 문서의 GLR `vit_large` 체크포인트는 약 1.6GB, `edge_xxs`는 약 33MB다. GMR `vit_large`는 약 1.9GB이며 OpenXR mapper는 약 2.7MB다. 모두 TFLite 형식이지만, 형식이 같다고 배포 성격까지 같은 것은 아니다. 고정밀 offline fitting과 interactive preview, 모바일 capture와 서버 batch는 latency·메모리·정확도 예산이 다르다.

따라서 preset별로 p50/p95 latency, peak RSS·VRAM, 첫 checkpoint download와 warm cache 시간, frame drop, landmark confidence 분포를 분리해 측정한다. tracker가 매 프레임 detector를 실행하지 않는 최적화는 평균 지연을 줄이지만, 빠른 퇴장·재진입이나 가림 뒤 잘못된 ROI를 오래 유지할 수 있다. 얼굴이 작거나 흐린 경우 권장되는 sliding-window detector는 더 강하지만 느리므로, confidence 하락 시에만 승격하는 routing rule이 필요하다.

모델 파일은 첫 사용 때 HTTP, Hugging Face 또는 Kaggle에서 받아 cache한다. 프로덕션에서는 동적 download를 그대로 허용하지 말고 checkpoint URL·hash·metadata, GNM major version, preset, TFLite runtime과 Python dependency lock을 artifact manifest로 고정한다. cache가 비어 있는 새 노드와 외부 host 장애를 포함한 cold-start 시험도 해야 한다.

## OpenXR 매핑은 호환 계층이지 정확도 증명서가 아니다

OpenXR Mapper가 68개 표준 blendshape를 출력하면 Unity·Unreal·Blender·Android XR rig에 연결하기 쉬워진다. 하지만 표준 channel 이름이 있다고 캐릭터의 표정이 자동으로 자연스러워지는 것은 아니다. source GNM의 383차원 표현을 68개 channel로 줄이는 순간 정보 손실이 생기며, 대상 rig의 neutral pose·jaw pivot·eyelid·tongue topology가 다르면 같은 값도 다른 표정을 만든다.

검증 fixture는 neutral, blink, wink, jaw open, lip corner pull, cheek raise, eye gaze와 tongue articulation을 포함한다. channel 범위 `[0, 1]`, 좌우 대칭, overshoot, frame-to-frame derivative와 neutral 복귀 시간을 비교한다. selective smoothing이 떨림을 줄이는 대신 빠른 입 모양을 늦추지 않는지도 봐야 한다. [AutoRemesher의 쿼드 리메싱 글](/posts/github-trending-autoremesher-quad-remeshing-3d-pipeline/)에서 얼굴 표정용 topology는 자동 정리만으로 승인하기 어렵다고 본 이유가 여기에도 적용된다. parameter mapping과 target rig topology를 하나의 회귀 세트로 묶어야 한다.

## 표현 편향과 개인정보는 “비식별 파라미터” 문장으로 끝나지 않는다

공식 자료는 consented 또는 synthetic data만 사용했고, 예측 파라미터는 개인 식별을 목적으로 하지 않는다고 설명한다. 동시에 GNM Head 문서는 학습 데이터가 binary gender category와 네 개의 넓은 demographic group을 사용해 인간 다양성을 완전히 대표하지 못한다고 명시한다. 이 두 사실을 함께 읽어야 한다.

semantic identity sampler가 gender·ethnicity label로 얼굴을 생성할 수 있다는 점은 편리하지만, 제품 taxonomy로 그대로 노출하면 사람의 정체성을 제한된 외형 범주로 환원할 수 있다. 얼굴 fitting 품질도 전체 평균 하나로 보고하면 특정 피부색, 연령, 얼굴 형태, 보조기기나 표정에서의 체계적 실패를 숨긴다. 집단별 sample 수, landmark·surface·jitter 오차와 failure rate를 분리하고, 기준 미달 집단이 있으면 자동 아바타 생성이나 분석 기능의 적용 범위를 줄여야 한다.

또한 “파라미터가 고유 식별자가 아니다”는 설명이 원본 사진·영상, 얼굴 crop, landmark trajectory, reconstructed mesh의 개인정보 위험을 없애지는 않는다. 접근권한, 보존 기간, 삭제 전파, 외부 checkpoint host, debug render와 telemetry를 별도 데이터 흐름으로 문서화한다. 사람의 얼굴을 처리하는 서비스라면 지역별 생체정보·초상권 요건을 법무와 확인하고, 연구 PoC를 곧바로 신원 확인·감정 추론·채용 평가 같은 고위험 용도로 확대하지 않는다.

<img src="https://heracles-jo.github.io/assets/img/posts/google-gnm-parametric-human-head-model/risk-gates.svg" alt="GNM 얼굴 복원 파이프라인의 정확도 표현 편향 개인정보 OpenXR 호환성 위험과 승격 게이트" width="1200" height="760" loading="lazy">
_그림 2. 평균 render 품질 대신 identity 안정성, 집단별 실패율, 데이터 수명주기와 target rig 회귀를 각각 통과시켜야 한다._

## 도입 판단은 모델 데모보다 실패를 재현하는 능력에 달려 있다

GNM은 공개 3DMM에서 자주 빠졌던 안구·구강 구조를 포함하고, shape model부터 이미지·영상 fitting과 OpenXR 전달까지 한 저장소에서 제공한다는 점이 강하다. Apache-2.0, 여러 수치 backend와 OS별 CI도 연구 코드를 제품 후보로 검토하기 좋은 신호다. 반면 GNM Prediction은 2026년 12월 초기 공개 단계이고 공식 technical report가 아직 “coming soon”이다. README의 기능 설명과 demo만으로 정확도 우위를 확정하면 안 된다.

2주 PoC라면 다음을 남긴다.

- consent가 확인된 내부 corpus와 synthetic edge case, 실패 유형별 label
- 동일 인물 identity 분산, landmark·surface 오차, temporal jitter와 재획득 시간
- `vit_large`·`edge_xxs`의 latency·메모리·cold-start·비용 비교
- 집단별 오차와 자동 처리 중단 threshold
- checkpoint·dependency·입력·출력·설정 hash를 묶은 재현 manifest
- OpenXR 68 channel과 실제 target rig의 animation 회귀 영상
- 원본·crop·landmark·mesh·debug artifact의 보존·삭제 증거

[ArmorPaint PBR 텍스처 파이프라인](/posts/armorpaint-pbr-texture-pipeline/)처럼 3D 자산은 mesh만 맞아도 끝나지 않는다. texture, rig, animation, renderer와 downstream export가 같은 세대인지 확인해야 한다. GNM의 실무 가치는 “사진을 3D 얼굴로 바꾼다”는 데모가 아니라, **얼굴 관측을 설명 가능한 파라미터와 표준 animation channel로 바꾸고 그 과정의 오차·편향·데이터 책임을 측정할 수 있게 하는가**에 달려 있다.

## 1차 자료

- [Google GNM 공식 저장소와 ecosystem README](https://github.com/google/GNM)
- [GNM Head 모델 문서](https://github.com/google/GNM/blob/main/gnm/shape/README.md)
- [GNM Prediction 파이프라인 문서](https://github.com/google/GNM/blob/main/gnm/prediction/README.md)
- [GNM Head technical report, arXiv:2607.23687](https://arxiv.org/abs/2607.23687)
- [GNM 프로젝트 페이지와 data provenance 설명](https://google.github.io/GNM/)
- [Apache-2.0 및 third-party component license](https://github.com/google/GNM/blob/main/LICENSE)

기능, 모델 크기, 저장소 활동과 Trending 수치는 2026년 12월 20일 KST 공개 자료 스냅샷이다. 실제 배포 전에는 고정한 commit·checkpoint·runtime 조합으로 다시 검증해야 한다.
