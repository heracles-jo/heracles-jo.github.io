---
title: "openpilot 로보틱스 운영체제: 운전자 보조 소프트웨어의 안전 검증 경계"
description: "openpilot Level 2 ADAS를 panda 안전 모델, 운전자 모니터링, SIL·HIL·도로 시험, CAN 포트와 fork 변경 통제로 검증하는 기준을 정리한다."
author: heracles-jo
date: 2026-12-02 12:30:00 +0900
categories: [AI Infrastructure, Hardware]
tags: [openpilot, adas, robotics, functional-safety, hardware-in-the-loop]
image:
  path: https://heracles-jo.github.io/assets/img/posts/openpilot-adas-safety-validation/cover.svg
  alt: "openpilot Level 2 운전자 보조 시스템의 인지 제어 panda 안전 운전자 모니터링 검증"
---

차선 중앙 유지와 적응형 주행을 잘 수행하는 영상은 운전자 보조 소프트웨어의 일부만 보여 준다. 실제 안전 경계는 카메라 인지가 틀렸을 때, CAN 메시지가 지연되거나 잘못된 torque를 요구할 때, 운전자가 전방을 보지 않을 때, 차량 포트와 fork가 업데이트되며 기존 제한을 바꿀 때 드러난다. **Level 2 ADAS의 안전성은 모델 정확도 하나가 아니라 운전자 책임, 차량 제어 제한, 고장 시 해제, 변경 통제를 겹쳐 만든 운영 속성**이다.

[commaai/openpilot](https://github.com/commaai/openpilot)은 지원 차량의 기존 ADAS를 업그레이드하는 오픈소스 로보틱스 운영체제다. 공식 설명은 openpilot을 SAE Level 2 운전자 보조로 규정하며 운전자가 항상 도로를 주시하고 즉시 제어할 책임이 있음을 강조한다. 차량 CAN과 직접 맞닿는 panda 안전 코드, 운전자 모니터링, 차량별 interface와 주행 stack이 분리돼 있다는 점은 검증 경계를 이해하는 데 유용하다.

2026년 12월 19일 KST 확인 시점에 저장소는 65,861 stars와 11,619 forks, MIT 라이선스를 표시했고 12월 17일까지 변경이 이어졌다. 최근 정식 릴리스는 12월 15일의 `v1.0`이었다. 이 값은 **백필 작성 시점의 공개 스냅샷**이며 2026년 12월 2일 GitHub Trending의 정확한 순위나 당시 활동량을 뜻하지 않는다. 대규모 커뮤니티와 빠른 릴리스는 검토할 이유이지 특정 차량·지역·fork의 안전 승인 증거가 아니다.

## Level 2라는 말은 기능 등급보다 책임 경계를 먼저 정한다

openpilot이 steering과 acceleration·braking 일부를 수행해도 운전자가 주행 환경을 계속 감시해야 한다. 이 전제는 제품 UI 문구에만 있지 않다. 운전자 모니터링, 경고 단계, disengagement, 차량의 원래 제동·조향 시스템과의 상호작용, 설치 상태가 모두 같은 책임 모델을 지지해야 한다.

따라서 검증은 다음 질문에서 시작한다.

- 시스템이 활성화 가능한 속도·도로·차량 상태를 명확히 제한하는가.
- 운전자가 steering wheel·brake·accelerator로 언제든 우선권을 되찾는가.
- camera·CAN·model·process 이상이 발생하면 제어 요구가 허용 범위 안에서 중단되는가.
- 운전자 모니터링이 시선 이탈과 반응 부재를 탐지하고 단계적으로 경고·해제하는가.
- 화면과 음성이 자동화 능력을 과장해 hands-off 또는 무감시 사용을 유도하지 않는가.

[NVIDIA Cosmos의 Physical AI](/posts/github-trending-nvidia-cosmos-physical-ai/)가 세계 모델과 합성 데이터로 물리 AI 학습 범위를 넓히는 문제를 다뤘다면, openpilot은 학습 결과가 실제 차량 actuator에 연결될 때 필요한 제한과 책임을 보여 준다. 더 좋은 perception model이 안전 계층과 운전자 책임을 없애지는 않는다.

<img src="https://heracles-jo.github.io/assets/img/posts/openpilot-adas-safety-validation/safety-architecture.svg" alt="openpilot의 센서 인지 planning control panda CAN 안전 계층과 운전자 모니터링 구조" width="1200" height="760" loading="lazy">
_주행 stack이 제어를 제안하더라도 panda와 차량 자체 제어기, 운전자 override가 독립된 제한 계층으로 남아야 한다._

## panda safety는 모델 밖의 독립 제약으로 검증한다

openpilot의 중요한 경계는 [panda](https://github.com/commaai/panda)다. panda는 차량 CAN과 host 사이에서 안전 정책을 실행하며, 허용된 message와 steering·longitudinal command의 한도, driver input에 따른 차단을 다룬다. 핵심 원칙은 Linux process와 주행 모델이 잘못된 명령을 만들더라도 microcontroller 쪽 안전 코드가 무제한 actuator 권한을 주지 않는다는 것이다.

그러나 별도 MCU에 코드가 있다는 사실만으로 안전이 완성되지는 않는다. 차량별 safety mode와 CAN fingerprint, torque·rate limit, relay와 fault 처리, heartbeat timeout을 실제 firmware와 harness 조합에서 시험해야 한다.

| 고장 주입 | 기대 동작 | 실패 판정 |
|---|---|---|
| host heartbeat 중단 | panda가 제어 메시지를 중단하고 차량 기본 상태로 복귀 | 마지막 steering·accel 요청이 계속 유지됨 |
| 허용되지 않은 CAN ID | 전송 차단과 진단 가능한 기록 | bus에 그대로 전달되거나 다른 ID로 우회 가능 |
| torque·rate 초과 | safety limit에서 거부 | host parameter 변경만으로 제한이 확대됨 |
| 운전자 steering·brake 입력 | driver override가 우선 | software command가 사람 입력과 경쟁하거나 지연됨 |
| 잘못된 차량 safety mode | engage 거부 또는 명시적 fault | 유사 fingerprint를 근거로 다른 차량 제한을 적용 |

`controls` 테스트가 통과해도 panda firmware build, bootstub, harness와 차량 ECU 상태가 다르면 결과가 달라질 수 있다. firmware hash, board revision, harness, vehicle fingerprint, DBC와 safety configuration을 주행 log에 묶어야 한다. “같은 openpilot 버전”만으로 재현성을 주장할 수 없다.

## 운전자 모니터링은 경고 정확도와 행동 결과를 함께 본다

운전자 모니터링은 얼굴·시선 모델의 precision·recall 문제인 동시에 인간-기계 상호작용 문제다. 선글라스, 야간, 역광, 카메라 가림, 얼굴 특성 차이에서 false negative가 나면 무감시 상태를 놓칠 수 있다. 반대로 잦은 false positive는 사용자가 카메라를 가리거나 경고를 무시하게 만든다.

검증셋에는 단순한 정면 얼굴 영상보다 실제 실패 조건이 필요하다.

- 낮·밤·터널·역광과 다양한 안경·마스크·모자
- 짧은 mirror 확인과 장시간 phone·center display 주시의 구분
- head pose와 eye gaze가 엇갈리는 상황
- 카메라 가림·재부팅·frame drop·timestamp 지연
- 여러 경고 뒤 운전자가 반응하지 않는 상태와 disengagement 시간
- 차종별 운전 자세, 좌·우핸들, camera 설치 오차

frame 단위 정확도보다 `attention loss → alert → disengagement` 시간, 재참여율, 반복 오경보, camera unavailable 상태의 engage 제한을 측정해야 한다. [Frigate의 엣지 비디오 AI 운영](/posts/github-trending-edge-video-ai-frigate/)에서 탐지 정확도와 알림 pipeline을 분리했듯, monitoring model 점수와 경고 정책의 효과도 분리한다.

## SIL·HIL·도로 시험은 서로 대체하지 않는다

안전 검증은 빠른 software-in-the-loop에서 시작해 hardware-in-the-loop와 제한된 도로 시험으로 좁혀 가야 한다. 각 단계가 잡는 실패가 다르다.

### SIL: 결정 논리와 대규모 회귀

기록된 route와 synthetic scenario를 재생해 perception·planning·controls 출력, engage 조건, alert와 process failure를 반복한다. 동일 입력에서 upstream과 변경 branch의 steering·acceleration request, lead 처리, lane change와 driver monitoring event를 비교한다. 빠르고 재현 가능하지만 실제 CAN timing, 전원, sensor fault와 차량 dynamics를 완전히 재현하지 못한다.

### HIL: 시간·버스·전원·장치 경계

실제 comma 장치와 panda, harness 또는 ECU simulator를 연결해 CAN load, dropped frame, delayed timestamp, ignition transition, brownout, thermal throttling, USB 단절을 주입한다. 여기서는 평균 FPS보다 deadline miss, stale message 차단, heartbeat timeout, reboot 뒤 safe state와 log 완전성이 중요하다.

### 폐쇄 코스와 제한 도로: 사람과 차량의 상호작용

SIL·HIL을 통과한 build만 낮은 속도와 안전 운전자, 명시된 route에서 시험한다. cut-in, 급곡선, 공사 구간, 희미한 차선, 정지 차량, 비·눈·역광처럼 ODD 경계의 상황을 단계적으로 추가한다. 공개 도로 시험은 결함 탐색을 처음 시작하는 장소가 아니라 이미 좁혀진 가설을 확인하는 마지막 단계여야 한다.

[MicroDuck 로봇 운영](/posts/microduck-rl-robot-operations/)에서 production code path를 simulator와 실기기에서 공유하되 network loss·battery·deadline을 별도로 주입했듯, openpilot도 replay 성공과 실제 차량 안전을 같은 것으로 취급하면 안 된다. simulation은 위험한 변화의 수를 줄이고, HIL은 hardware timing을 드러내며, 도로 시험은 남은 물리·인간 변수를 확인한다.

## 차량 포트와 fork는 제품 기능이 아니라 안전 변경이다

openpilot fork는 UI, tuning, 미지원 차량 포트를 빠르게 추가할 수 있다. 그러나 safety limit 완화, driver monitoring 비활성화, experimental longitudinal 확대, fingerprint 우회는 편의 기능이 아니라 안전 경계를 바꾸는 변경이다. upstream commit 수만 비교해서는 위험을 알 수 없다.

변경 검토는 영역별 owner를 요구한다.

1. **CAN·panda**: safety mode, TX allowlist, torque·rate, heartbeat와 relay
2. **차량 interface**: fingerprint, DBC signal, actuator scaling, stock ECU 상호작용
3. **controls**: lateral·longitudinal tuning, saturation, fallback와 alert
4. **monitoring·UI**: attention threshold, warning cadence, engage 설명
5. **운영**: update signing, release channel, rollback, log와 privacy

upstream safety test 통과가 새 차종의 물리 한계와 ECU 동작을 증명하지는 않는다. 테스트나 기본 limit를 바꿨다면 변경한 invariant와 별도 safety case가 필요하다.

[PLFM Radar의 오픈 하드웨어 검증](/posts/plfm-radar-open-hardware-validation/)에서 schematic과 firmware 공개가 실제 RF 성능·규제·제조 편차 검증을 대신하지 않았듯, 차량 포트 코드가 공개돼 있다는 사실도 harness 설치, ECU variant, steering rack과 brake dynamics의 검증을 대신하지 않는다.

## 승격 게이트는 주행 거리보다 실패에서 안전하게 빠지는 능력을 본다

<img src="https://heracles-jo.github.io/assets/img/posts/openpilot-adas-safety-validation/validation-workflow.svg" alt="openpilot 변경을 SIL HIL 폐쇄 코스 제한 도로 배포로 승격하는 안전 검증 흐름" width="1200" height="760" loading="lazy">
_각 단계는 성능 향상보다 독립 제한, 운전자 override, fault disengagement와 rollback 증거를 먼저 요구한다._

| 검증 축 | 최소 증거 | 중단 조건 |
|---|---|---|
| 기능 경계 | 지원 차종·기능·ODD, Level 2 사용자 설명 | 시스템 능력이 과장되거나 unsupported 상태에서 engage |
| panda safety | CAN allowlist, limit, timeout, override fault injection | host 또는 설정으로 독립 제한을 우회 가능 |
| monitoring | 조건별 탐지, alert 시간, camera fault 처리 | 장시간 무주의를 놓치거나 monitoring 없이 정상 engage |
| SIL | route replay diff, regression scenario, process fault | 핵심 제어 변화의 원인과 기대치를 설명할 수 없음 |
| HIL | bus timing, power·thermal·disconnect, safe reboot | stale command·deadline miss 뒤 actuator 요청이 남음 |
| 도로 시험 | 폐쇄 코스→제한 route, 안전 운전자, 사건 검토 | simulation에서 없던 위험 행동을 rollback 없이 확대 |
| 변경 통제 | fork diff, artifact hash, sign, canary와 rollback | 누가 safety invariant를 바꿨는지 추적 불가 |

주행 거리는 exposure 지표일 뿐이다. 쉬운 고속도로 누적 거리가 공사 구간, cut-in, camera 가림, CAN fault를 설명하지 못할 수 있으므로 scenario coverage, intervention, near-miss와 복구 시간을 함께 본다.

## 안전 승인 자료는 사건을 재현할 수 있는 단위로 남긴다

도로 시험의 한 번의 disengagement를 운전자 실수나 모델 결함으로 바로 분류하면 중요한 연쇄를 놓친다. 승인 가능한 사건 묶음에는 route segment, monotonic timestamp, camera·CAN 원본, calibration, vehicle fingerprint, panda firmware hash, openpilot commit, alert 상태와 운전자 입력이 함께 있어야 한다. 개인정보를 제거한 파생 영상만 남기더라도 원본과의 시간 대응, redaction 절차와 접근 권한을 기록해야 CAN event와 시각 상황을 다시 맞출 수 있다.

변경 전후 비교는 개입 횟수 하나로 끝내지 않는다. scenario별로 최초 위험 신호부터 alert, driver override, control 해제까지의 시간을 재고, 최대 steering·acceleration request와 panda 거부 횟수, stale frame·CAN 비율을 함께 본다. 새 build가 불필요한 해제를 줄였더라도 운전자에게 경고할 시간을 단축하거나 safety limit에 더 자주 기대면 개선으로 승인해서는 안 된다.

릴리스 승인에는 기능 owner와 별도로 safety reviewer가 필요하다. reviewer는 실패 scenario가 SIL에서 재생되는지, HIL에서 같은 timeout·override가 발생하는지, 차량별 제한을 바꾼 diff에 대응 테스트가 있는지 확인한다. 승인 예외에는 적용 차종과 firmware, 허용 route·속도, 안전 운전자 조건, 만료일을 적는다. 이 범위를 OTA 설정 하나로 확대할 수 있다면 승인 경계가 코드 밖에서 우회되는 것이므로 배포를 중단해야 한다.

openpilot을 검토할 때 질문은 “사람보다 잘 운전하는가”가 아니다. Level 2 시스템의 범위 안에서 **주행 stack이 틀려도 panda와 차량·운전자 override가 피해를 제한하는가, monitoring과 경고가 운전자 책임을 실제 행동으로 유지하는가, SIL·HIL·도로 시험과 fork governance가 변경마다 같은 안전 경계를 재검증하는가.** 이 세 가지가 반복 가능한 증거로 남을 때 오픈소스 ADAS는 데모가 아니라 통제 가능한 로보틱스 시스템이 된다.

## 1차 자료와 확인 범위

- [openpilot 저장소와 README](https://github.com/commaai/openpilot)
- [openpilot 공식 문서](https://docs.comma.ai/)
- [openpilot Safety](https://docs.comma.ai/concepts/safety/)
- [openpilot Limitations](https://github.com/commaai/openpilot/blob/master/docs/LIMITATIONS.md)
- [panda 저장소와 safety code](https://github.com/commaai/panda)
- [openpilot test routes와 replay 도구](https://github.com/commaai/openpilot/tree/master/tools)
- [openpilot 릴리스](https://github.com/commaai/openpilot/releases)

저장소 stars·forks·릴리스·활동 수치는 2026년 12월 19일 KST 검증 시점의 공개 스냅샷이다. 2026년 12월 2일의 Trending 순위나 역사적 인기도를 정확히 재현한다고 주장하지 않는다.
