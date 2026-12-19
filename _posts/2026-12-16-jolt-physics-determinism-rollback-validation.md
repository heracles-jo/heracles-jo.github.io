---
title: "Jolt Physics 멀티코어 물리 엔진: 결정론·롤백·충돌 검증 기준"
description: "Jolt Physics의 멀티스레드 결정론, rollback 상태, CCD, large world와 thread safety를 게임 엔진 통합 전에 검증하는 기준을 정리한다."
author: heracles-jo
date: 2026-12-16 08:10:00 +0900
categories: [Software Engineering, Developer Tools]
tags: [jolt-physics, game-engine, physics-simulation, determinism, multithreading]
image:
  path: https://heracles-jo.github.io/assets/img/posts/jolt-physics-determinism-rollback-validation/cover.svg
  alt: "Jolt Physics 멀티코어 시뮬레이션에서 결정론, 롤백, CCD와 thread safety를 검증하는 구조"
---

물리 엔진 demo에서 상자가 무너지지 않고 차량이 달린다는 사실은 통합의 출발점일 뿐이다. 실제 게임에서는 같은 입력을 다시 재생했을 때 body state가 같아야 하고, 네트워크 correction 뒤 rollback과 resimulation이 수렴해야 하며, 빠른 projectile이 얇은 벽을 통과하지 않아야 한다. thread 수를 늘린 뒤 드물게 접촉 순서가 달라지는 문제는 평균 FPS가 좋아도 출시를 막는다.

[jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics)는 멀티코어 실행과 SIMD를 중심으로 설계된 C++ 물리 엔진이다. rigid body, constraint, character, vehicle, soft body, continuous collision detection와 double-precision large world 구성을 제공한다. 공식 architecture 문서는 결정론 조건과 multithreaded access 규칙을 상세히 설명한다. 도입 판단의 핵심은 기능 목록이 아니라 **게임의 상태·입력·스케줄링 계약 안에서 같은 물리 결과를 반복해 만들 수 있는가**다.

2026년 12월 19일 KST 확인 시점에 저장소는 약 1.33만 stars, MIT 라이선스였고 최신 정식 릴리스는 11월 14일의 `v5.7.0`이었다. 릴리스 노트에는 fixed timestep 권고, CCD 중 활성화된 body의 out-of-bounds read 수정, serialization 누락 수정 등이 포함됐다. master의 API changes에는 11월 30일 binary serialization format 변경도 기록돼 있었다. 이는 성숙한 엔진에서도 결정론·충돌·저장 형식 경계가 계속 수정된다는 뜻이지, 특정 배포가 불안정하다는 단정은 아니다.

## 결정론은 같은 `Update()` 호출보다 넓은 계약이다

공식 문서는 simulation을 수정하는 API가 같은 순서로 호출되고, 같은 timestep과 입력 상태를 사용하며, 필요한 build 설정이 일치할 때 결정론을 기대할 수 있다고 설명한다. 2026년 변경으로 `PhysicsSettings::mDeterministicSimulation` 옵션은 제거됐고 simulation은 항상 deterministic 경로를 사용한다. 하지만 이것이 모든 플랫폼·모든 게임 코드에서 자동으로 같은 bit pattern을 만든다는 뜻은 아니다.

![Jolt Physics 결정론을 입력 순서, fixed step, build, job system과 상태 hash로 검증하는 구조](https://heracles-jo.github.io/assets/img/posts/jolt-physics-determinism-rollback-validation/determinism-harness.svg)
_그림 1. 결정론은 엔진 옵션 하나가 아니라 프레임 시작 상태와 외부 mutation 순서가 같은지 검증하는 replay 계약이다._

동일 플랫폼과 cross-platform 결정론을 분리한다. `JPH_CROSS_PLATFORM_DETERMINISTIC`은 FMA 같은 부동소수점 경로에 영향을 준다. 먼저 같은 executable에서 thread 수 1·2·N과 scheduling을 반복하고, 그다음 compiler·CPU·OS 조합을 비교한다.

replay harness는 매 step에 다음을 hash한다.

- body ID, transform, velocity, active state
- constraint priority와 contact key
- character·vehicle subsystem state
- 게임 코드의 add/remove/setter command 순서

hash 불일치가 발생하면 최초 divergence frame을 찾고 그 직전 state를 저장한다. 최종 위치만 비교하면 10초 전에 시작된 미세한 차이를 찾기 어렵다. [MicroDuck 로봇 RL 운영 글](/posts/microduck-rl-robot-operations/)에서 simulation 성공과 실제 제어 재현을 분리했듯, 물리 결정론도 눈으로 비슷해 보이는 궤적이 아니라 frame별 증거로 판단한다.

state hash는 메모리 덤프를 그대로 해시하지 않는다. padding byte, pointer, container 순서는 실행마다 달라질 수 있으므로 stable BodyID 순으로 필드를 직렬화하고 float bit pattern 또는 합의한 양자화 값을 사용한다. 진단용 hash와 네트워크 판정용 tolerance를 분리하면 작은 부동소수점 차이를 숨기지 않으면서도 gameplay 허용 오차를 표현할 수 있다. 실패 artifact에는 frame의 command stream, build flags, worker 수, 이전 checkpoint를 묶어 단일 테스트로 재생 가능하게 남긴다.

## rollback state는 게임 세계 전체를 저장하지 않는다

`StateRecorder`는 simulation state를 저장·복원하고 validation mode로 결정론을 확인할 수 있다. 그러나 공식 문서는 엔진 update가 수정한 상태만 저장하며 friction, restitution, motion quality 같은 configuration은 사용자가 별도로 보존해야 한다고 명시한다. body·constraint의 생성과 제거, gameplay component, animation, input queue, RNG도 physics snapshot 하나로 자동 복원되지 않는다.

따라서 rollback layer는 세 부류를 관리한다.

1. **Jolt가 저장하는 동적 상태**: 위치, 속도, 활성화와 solver 관련 state
2. **게임이 재적용할 물리 설정**: friction 변경, shape 교체, motion type, filter·sensor 상태
3. **외부 세계 상태**: entity 생명주기, ability, animation, projectile ownership, random seed

body ID와 constraint ordering도 중요하다. server와 client가 같은 물체를 다른 순서로 만들면 시작 state가 논리적으로 같아 보여도 solver ordering이 달라질 수 있다. command log에 stable entity ID와 예정 frame을 넣고 add/remove/update를 같은 순서로 재생한다. snapshot만 저장하고 생성·삭제를 추론하지 않는다.

rollback 검증에는 latency, jitter, packet loss와 late input을 주입하고 correction frame에서 여러 step을 재시뮬레이션한다. 결과 hash, correction 거리, frame budget과 snapshot memory를 본다. `StateRecorderFilter`로 state를 줄일 때는 잠들기 직전·깨어난 body의 누락을 시험한다.

rollback window는 네트워크 요구만으로 정하지 않는다. crowded combat 장면에서 snapshot 한 개의 byte, restore 시간, 한 render frame 안에 가능한 resimulation step 수를 측정해 메모리와 CPU 예산에서 역산한다. 평균 60 Hz 장면이 아니라 constraint가 많은 차량 충돌, 대량 projectile, body 생성·삭제가 겹친 frame을 사용한다. correction이 budget을 넘을 때 simulation step을 버릴지, 화면 보정을 늘릴지, server state로 snap할지 정책도 replay 결과에 포함해야 한다.

## CCD는 켰다는 사실보다 tunneling corpus가 중요하다

Jolt의 continuous collision detection는 빠른 body가 step 사이에서 얇은 geometry를 통과하는 문제를 줄인다. 모든 body에 적용하면 비용이 커지므로 shape·속도·회전별 검증이 필요하다. `v5.7.0`의 CCD 관련 수정도 이 경계가 민감함을 보여 준다.

테스트 corpus는 구·capsule·box projectile, 얇은 mesh, 움직이는 target, 회전 body와 sensor를 포함한다. 이동 거리를 obstacle 두께 대비 바꾸고 grazing angle도 넣는다. hit뿐 아니라 time of impact, normal, penetration과 재현 hash를 기록한다.

성공 판정은 충돌 callback 발생 여부 하나로 두지 않는다. projectile이 벽 앞에서 멈춰야 하는지, 반사·관통해야 하는지 gameplay 규칙별 oracle을 만들고 discrete와 CCD 경로의 contact layer·filter 결과를 비교한다. 속도와 두께의 경계값 주변을 자동 탐색하면 특정 상수에서만 생기는 tunneling을 찾기 쉽다. seed를 기록한 randomized sweep을 정기 회귀에 넣되, 발견된 실패는 작은 결정적 scene으로 축소해 golden corpus에 편입한다.

`v5.7.0`은 크게 다른 delta time의 warm-start impulse를 보완했지만 fixed step을 여전히 권고한다. render frame에 따라 physics dt를 흔들면 rollback과 결정론이 함께 약해진다. accumulator, 최대 catch-up step과 slow-frame 정책을 고정한다.

## large world는 double precision 하나로 끝나지 않는다

`JPH_DOUBLE_PRECISION`은 position을 double로 저장한다. 그러나 render transform, network serialization과 gameplay vector가 같은 좌표 의미를 써야 한다. physics만 double이고 나머지가 float world coordinate를 직접 쓰면 먼 좌표에서 jitter와 변환 오차가 나타난다.

![Jolt large world에서 physics double 좌표와 render·network·streaming 좌표계를 연결하는 검증 경계](https://heracles-jo.github.io/assets/img/posts/jolt-physics-determinism-rollback-validation/large-world-boundaries.svg)
_그림 2. 큰 좌표 지원은 자료형 선택이 아니라 좌표 변환, world streaming과 serialization이 같은 기준점을 쓰는지 검증하는 문제다._

origin 근처와 먼 좌표에서 같은 scene의 penetration, jitter, ray cast와 character ground detection을 비교한다. origin rebasing을 쓴다면 rebase frame의 body·constraint update와 network snapshot을 시험한다. region 경계에는 차량·ragdoll처럼 여러 body가 묶인 객체를 통과시킨다.

[AutoRemesher 쿼드 리메싱 글](/posts/github-trending-autoremesher-quad-remeshing-3d-pipeline/)과 [Spirula Studio Gaussian Splatting 글](/posts/spirula-studio-gaussian-splatting-pipeline/)처럼 collision mesh도 render mesh와 분리해 scale, winding, convex decomposition과 LOD 전환을 fixture로 고정한다.

## thread safety는 locking API를 쓰는 것보다 호출 시점을 지키는 일이다

공식 문서는 multi-threaded access에 BodyID와 locking interface를 권장한다. `PhysicsSystem::Update` 중 임의 mutation은 금지되고 contact·activation callback은 여러 thread에서 호출된다. callback의 불안정한 상태 접근과 무잠금 container 쓰기는 엔진 밖 race를 만든다.

통합 계층은 명령과 이벤트를 분리한다. gameplay thread는 mutation을 queue에 넣고 정해진 physics phase에서 적용한다. callback은 최소 데이터만 thread-safe buffer에 기록하고 update 뒤 event로 변환한다. pointer를 장기 보관하지 말고 BodyID로 제거·재사용을 검출하며, 여러 body는 multi-lock API로 잠근다.

ThreadSanitizer build, 높은 body churn, callback 폭주, add/remove와 query 경쟁을 반복한다. 성능 회귀에는 평균 update뿐 아니라 job queue tail, lock contention과 worst frame을 포함한다.

## 업그레이드는 replay와 serialization fixture로 승인한다

Jolt의 APIChanges에는 breaking API와 SaveBinaryState 변경이 명시된다. binary state를 save game·replay에 쓰면 과거 blob 호환을 가정하지 말고 `_SBS_` 표시와 version별 golden fixture를 확인한다.

[ArmorPaint PBR 텍스처 파이프라인](/posts/armorpaint-pbr-texture-pipeline/)에서 asset format과 GPU 결과를 함께 회귀시켰듯, physics upgrade도 compile 성공보다 scene replay가 중요하다. [LingBot-Map 3D 재구성 글](/posts/github-trending-lingbot-map-streaming-3d-reconstruction/)과 연결되는 streaming world에서는 region load/unload 중 body ID와 collision state도 fixture에 넣는다.

업그레이드 matrix는 이전 production tag가 만든 replay·save blob을 새 tag에서 읽는 방향과, 새 tag의 결과를 이전 client가 거부하는 방향을 모두 포함한다. binary format이 호환되지 않는다면 암묵적 parse 실패에 기대지 말고 application envelope에 engine tag, build options, schema version과 checksum을 넣는다. save migration은 원본을 보존한 복사본에서 수행하고, load 후 첫 frame state hash뿐 아니라 수백 step 재생 결과까지 비교해야 한다. 즉시 복원은 같아도 solver cache 차이가 뒤늦게 divergence를 만들 수 있다.

| 검증 축 | 최소 증거 | 중단 조건 |
|---|---|---|
| 결정론 | frame별 state hash, thread·platform matrix | 같은 입력의 최초 divergence를 설명 못함 |
| rollback | snapshot+command log 재생, correction 수렴 | 생성·삭제·설정 변경이 복원되지 않음 |
| CCD | shape·속도·두께 corpus의 hit·TOI | 특정 각도·dt에서 tunneling이 반복됨 |
| large world | 거리별 jitter·query·rebase 결과 | physics와 render·network 좌표가 불일치 |
| thread safety | TSan, churn, callback·lock stress | update 중 mutation 또는 callback race 발생 |
| 업그레이드 | golden replay·save blob·API change review | 과거 상태가 조용히 다르게 복원됨 |
| 성능 | p50·p95·max step, jobs, contention | 평균은 빠르지만 rollback·crowded scene이 frame budget 초과 |

Jolt는 결정론·상태 저장·large world 요구를 API에서 직접 다룬다. 그러나 rollback netcode, entity lifecycle과 cross-platform replay는 게임 코드가 완성해야 한다. 엔진의 결정론만으로 외부 mutation과 build 차이는 사라지지 않는다.

도입 기준은 세 질문으로 압축된다. **같은 command stream을 thread·platform matrix에서 frame별로 재현할 수 있는가. rollback이 Jolt state뿐 아니라 게임의 생성·설정·RNG를 같은 순서로 복원하는가. CCD·large world·callback 경쟁의 최악 조건이 frame budget과 안전 기준을 통과하는가.** 이 세 가지를 자동 replay로 증명할 때 Jolt는 빠른 demo 엔진이 아니라 네트워크 게임과 큰 세계를 지탱하는 물리 계층이 된다.

## 1차 자료와 확인 범위

- [Jolt Physics 공식 저장소와 README](https://github.com/jrouwe/JoltPhysics)
- [Architecture 문서: multithreaded access·deterministic simulation](https://jrouwe.github.io/JoltPhysics/)
- [StateRecorder API](https://jrouwe.github.io/JoltPhysics/class_state_recorder.html), [StateRecorderFilter](https://jrouwe.github.io/JoltPhysics/class_state_recorder_filter.html)
- [Build options: cross-platform determinism·double precision](https://jrouwe.github.io/JoltPhysics/md__build_2_r_e_a_d_m_e.html)
- [`v5.7.0` release](https://github.com/jrouwe/JoltPhysics/releases/tag/v5.7.0)
- [Release Notes](https://jrouwe.github.io/JoltPhysics/md__docs_2_release_notes.html), [Breaking API Changes](https://jrouwe.github.io/JoltPhysics/md__docs_2_a_p_i_changes.html)

저장소 수치, 최신 정식 릴리스와 master API change 언급은 2026년 12월 19일 KST 공개 GitHub API·공식 문서 확인 시점의 스냅샷이다. 실제 통합에서는 사용하는 tag, compiler와 CMake option을 함께 고정해야 한다.
