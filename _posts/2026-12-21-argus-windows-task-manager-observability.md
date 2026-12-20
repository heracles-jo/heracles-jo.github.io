---
title: "Argus Windows 작업 관리자: 30일 이력·MCP 진단 검증"
description: "Argus의 Windows 네이티브 수집, 30일 프로세스 이력, 특권 서비스와 MCP 조회 구조를 분석하고 작업 관리자 대체 전 성능·권한·복구 검증 기준을 정리한다."
author: heracles-jo
date: 2026-12-21 08:35:00 +0900
categories: [Developer Tools, Observability]
tags: [argus, windows-task-manager, process-observability, mcp, rust]
image:
  path: https://heracles-jo.github.io/assets/img/posts/argus-windows-task-manager-observability/cover.svg
  alt: "Argus가 Windows 프로세스와 하드웨어 데이터를 수집해 실시간 화면, 30일 이력, MCP 진단으로 제공하는 구조"
---

Windows PC가 오후 3시쯤 느려졌는데 지금은 정상이라면 기본 작업 관리자로 원인을 되짚기 어렵다. 최근 60초 그래프는 현재 상태를 보여 주지만, 이미 종료된 프로세스가 CPU·디스크·네트워크를 얼마나 사용했는지는 남지 않는다. Sysinternals 도구를 조합하면 더 깊게 볼 수 있지만, 평상시 수집과 사후 분석을 한 화면에서 이어 주는 운영 모델은 별도로 설계해야 한다.

[Ray-lea/Argus](https://github.com/Ray-lea/Argus)는 이 간극을 **빠른 작업 관리자 UI, 로컬 프로세스 이력, 파일·포트·서비스 진단, 선택적 특권 서비스와 읽기 전용 MCP 접근**으로 묶는다. 2026년 12월 21일 08:48 KST 전후 GitHub Trending weekly에는 `11,610 stars this week`로 표시됐고, [GitHub API 저장소 메타데이터](https://api.github.com/repos/Ray-lea/Argus) 확인 시점에는 29,088 stars, 967 forks, AGPL-3.0-or-later 라이선스, 186개의 열린 issue·PR과 12월 21일 KST까지 이어진 커밋 활동이 확인됐다. 최신 정식 릴리스는 12월 17일의 `v0.9.1`이다. 수치는 관심도와 개발 활동의 스냅샷일 뿐 안정성이나 성능 우위를 보증하지 않는다. 이번 실행에서는 Search Console·Analytics의 실제 검색어와 유입 데이터에 접근하지 못했으므로 선정 근거로 사용하지 않았다.

## 후보 비교: Windows 사후 진단이라는 빈 검색 의도

| 후보 | 확인 시점 신호 | 중복·검색 의도 판단 |
|---|---:|---|
| [Argus](https://github.com/Ray-lea/Argus) | weekly 11,610, API 29,088 stars, `v0.9.1`, AGPL-3.0-or-later | Windows 작업 관리자 대체보다 **과거 장애 시점의 프로세스 원인을 로컬 이력으로 복원하는 법**이라는 독립 의도가 있어 선택했다. |
| [Google GNM](https://github.com/google/GNM) | daily 1,241 stars today | 전날 [3D 얼굴 복원·OpenXR 검증](/posts/google-gnm-parametric-human-head-model/)으로 발행해 제외했다. |
| [Immich](https://github.com/immich-app/immich) | daily 684 stars today, API 122k+ stars | 셀프호스팅 사진의 원본·DB 복구 문제는 기존 [Immich 데이터 거버넌스 글](/posts/github-trending-immich-self-hosted-photo-governance/)과 검색 의도가 같다. |
| [Decepticon](https://github.com/BitterSecurity/Decepticon) | weekly 9,188, API 21,083 stars, Apache-2.0 | 자율 레드팀 에이전트는 AI 보안 감사·취약점 검증 클러스터와 권한·증거 질문이 겹친다. |
| [LibreDesk](https://github.com/abhinavxd/libredesk) | weekly 1,794, API 5,586 stars, `v2.10.0` | 단일 바이너리 고객지원 데스크는 장기 가치가 있지만 CRM·협업 플랫폼 비교 의도와 인접한다. |

Argus의 핵심 검색 의도는 “예쁜 작업 관리자를 설치할까”가 아니다. **Windows 장애가 지나간 뒤 어느 프로세스가 자원을 썼는지 재구성하고, 그 증거를 신뢰할 수 있는 범위와 특권 기능의 경계를 어떻게 정할 것인가**다. 이 질문은 개인 개발 PC뿐 아니라 빌드 머신, QA 장비, 현장용 Windows 단말의 간헐적 성능 장애에도 반복된다.

## 실시간 화면보다 데이터 경로를 먼저 본다

공식 아키텍처 문서는 시스템을 네 계층으로 나눈다. `argus-core`가 Windows 네이티브 인터페이스에서 프로세스·하드웨어·연결 데이터를 읽고 이력과 시스템 작업을 맡는다. `argus-app`은 샘플링 주기와 설정, 작업 실행을 조정한다. `argus-view-logic`은 운영체제와 UI 프레임워크에서 분리된 표시 로직을 제공하고, `src-gpui`가 GPUI Kit로 창·표·곡선을 그린다. 필요할 때만 `argus-service`가 특권 작업과 커널 센서를 담당한다.

샘플링 스레드는 창이 전면, 최소화, 트레이 상태인지에 따라 주기를 바꾸고 불변 `Arc<Snapshot>`을 UI로 넘긴다. 프로세스 트리와 그룹은 매 프레임 JSON으로 직렬화하지 않고 인덱스로 구성한다. 이 구조는 화면 전환 속도뿐 아니라 “수집이 느린가, 정렬이 느린가, 렌더링이 느린가”를 분리해 회귀 테스트하기에 유리하다.

<img src="https://heracles-jo.github.io/assets/img/posts/argus-windows-task-manager-observability/architecture.svg" alt="Argus의 Windows 네이티브 수집, 선택적 특권 서비스, 스냅샷, GPUI 화면, 로컬 이력과 MCP 조회 데이터 흐름" width="1200" height="760" loading="lazy">
_그림 1. 실시간 화면, 이력 저장, 특권 작업, AI 조회는 같은 데이터에서 출발하지만 권한과 보존 범위는 분리해야 한다._

이 분리는 [Grafana Alloy로 텔레메트리 파이프라인을 통합할 때](/posts/grafana-alloy-observability-pipeline-migration/)와 비슷한 교훈을 준다. 수집기가 많은 신호를 보여 준다고 관측성이 완성되는 것은 아니다. 샘플링 주기, 누락 조건, 저장 대상, 보존 기간과 조회 권한을 알아야 사건 당시의 그래프를 증거로 사용할 수 있다.

## 30일 이력은 녹화 영상이 아니라 손실 있는 관측 모델이다

Argus는 기본적으로 30일 이력을 보관하고 그래프의 특정 시점을 클릭해 당시 자원 사용량이 높았던 프로세스를 보여 준다. CPU·메모리·I/O·디스크·GPU·네트워크별 상위 프로세스를 프레임마다 약 20개 저장하며 설정에 따라 약 40개 또는 모든 활성 프로세스로 늘릴 수 있다. 이 차이는 중요하다. 기본값에서는 낮은 사용량으로 오래 누적된 누수나 짧은 순간에만 등장한 하위 프로세스가 기록 밖에 있을 수 있다.

따라서 PoC에서는 의도적으로 CPU burst, 메모리 증가, 대용량 파일 쓰기, 네트워크 전송, GPU 부하와 자식 프로세스 종료를 만든다. 이벤트 발생 시각을 별도 로그에 남긴 뒤 Argus가 다음을 얼마나 재구성하는지 확인한다.

- 장애 시작·종료 시각과 곡선의 오차
- 프로세스 이름, PID 재사용과 생성 시각의 구분
- 종료된 자식 프로세스가 부모 애플리케이션 그룹에 귀속되는 방식
- 샘플링 사이에 끝난 짧은 burst의 누락률
- 절전·재부팅·앱 업데이트 전후 이력의 연속성
- 20개·40개·전체 기록 모드의 디스크 사용량과 조회 지연

[OpenSRE의 CI 실패 분석](/posts/opensre-ci-failure-analysis/)에서도 자동 진단은 결과 문장보다 재현 가능한 타임라인과 원격 check 재검증이 중요했다. 데스크톱 장애도 마찬가지다. “Chrome이 느리게 했다”가 아니라 **어느 시각에 어떤 프로세스 트리가 어떤 자원을 얼마나 사용했고, 같은 조건에서 다시 나타나는가**를 남겨야 조치로 이어진다.

## 자체 벤치마크는 제품 약속이 아니라 재현할 가설이다

Argus 문서는 유휴 PC와 바쁜 PC 두 대에서 페이지 전환·정렬·선택·콜드 스타트 시간을 측정해 Windows 작업 관리자보다 빠르다고 제시한다. 예를 들어 공개 표에서 콜드 스타트 중앙값은 유휴 환경 739ms 대 2,970ms, 바쁜 환경 1,015ms 대 6,215ms다. 측정 장비, Windows 11 26H2, 창 크기, 관리자 권한, 반복 횟수와 빌드 버전도 공개되어 있다는 점은 긍정적이다.

그러나 이 수치를 일반적인 우위로 옮기면 안 된다. 프로젝트가 고른 두 장비와 특정 Windows 빌드에서 수행한 자체 측정이며, 프로세스 수, 보안 제품, 다중 GPU, 원격 세션, 저사양 디스크, ARM64 환경이 달라지면 결과도 달라진다. 조직 PoC에서는 동일한 스크립트로 기본 작업 관리자, Argus, 필요하면 Process Explorer의 시작·정렬·검색 지연을 측정한다. 동시에 Argus 자체 CPU·메모리, 트레이 상주 비용, 이력 기록 I/O와 UI 정지 시간을 봐야 한다. 빠른 진단 도구가 장시간 상주하며 새로운 부하원이 되면 목적을 잃는다.

## 특권 서비스와 커널 센서는 편의 기능이 아니라 별도 신뢰 경계다

일반 권한만으로도 많은 프로세스를 볼 수 있지만, 서비스 관리, 다른 사용자 범위, 작업 관리자 대체, 일부 네트워크·센서 기능은 특권 서비스나 관리자 실행을 사용한다. CPU 온도·전력처럼 커널 접근이 필요한 값은 선택적으로 PawnIO 드라이버와 고정 모듈을 거친다. 공식 문서는 설치형을 `Program Files`에 두고, 특권 서비스가 필요한 휴대용 실행 파일을 사용자 쓰기 가능 폴더에 두면 실행 파일 교체를 통한 권한 상승 위험이 있다고 경고한다.

작업 관리자 대체 기능도 단순 바로가기 변경이 아니다. `taskmgr.exe`의 IFEO `Debugger` 값을 사용해 Argus 런처로 전달한다. 이 방식은 악성코드도 사용하는 레지스트리 메커니즘이라 일부 보안 제품이 위험 동작으로 탐지할 수 있다. 제거·업데이트 실패 후 Windows 작업 관리자를 복구할 수 있는지, `argus-taskmgr-recover.exe` 경로와 절차를 사전에 확인해야 한다. [Tiny11 Builder로 Windows 이미지를 경량화할 때](/posts/tiny11-builder-windows-image/)와 마찬가지로 시스템 기본 구성요소를 바꾸는 도구는 설치 성공보다 업데이트·제거·복구 경로가 더 중요하다.

하드웨어 센서도 모든 장치에서 같은 정확도를 내지 않는다. 문서는 Intel RST/VMD나 일부 RAID·벤더 NVMe 드라이버에 건강·온도 질의를 보내면 응답 누락뿐 아니라 시스템 정지나 커널 메모리 손상 위험이 있어 Windows 기본 저장 드라이버에만 해당 질의를 보낸다고 설명한다. 표시되지 않는 값은 오류가 아니라 의도적인 안전 경계일 수 있다. 센서 커버리지를 높이겠다고 비공식 드라이버나 강제 조회를 추가하기 전에 테스트 장비와 복구 이미지를 분리해야 한다.

## MCP 조회는 읽기 전용이어도 데이터 경계를 만든다

`v0.9.x`의 AI 접근은 기본적으로 꺼져 있다. 사용자가 켜면 같은 Windows 사용자만 접근할 수 있는 로컬 named pipe가 열리고, AI 클라이언트는 `argus.exe --mcp`를 stdio 서버로 실행한다. 도구는 현재 시스템 개요, 프로세스, 과거 metric·event·moment, 서비스와 시작 항목을 읽을 수 있지만 프로세스 종료나 서비스 변경은 할 수 없다.

설계상 좋은 제한도 있다. 명령줄과 실행 계정, 네트워크 연결·IP·MAC, 하드웨어 일련번호, 열린 핸들과 파일 점유 정보는 MCP에 제공하지 않는다. 사용자 경로와 네트워크 호스트도 일부 치환한다. 다만 프로세스 이름·설치 경로·서비스·시작 항목만으로도 조직의 소프트웨어 구성과 업무 단서를 추론할 수 있다. 로컬 pipe가 안전해도 클라이언트가 결과를 외부 모델 API로 보내면 데이터는 장치 밖으로 나간다.

따라서 AI 접근 PoC는 다음 조건을 명시한다.

1. 로컬 모델과 외부 모델 클라이언트를 구분하고 전송 로그를 확인한다.
2. 일반 사용자와 관리자 실행 시 반환 필드가 어떻게 달라지는지 비교한다.
3. MCP 도구별 최대 조회 기간·점 수와 timeout을 제한한다.
4. 민감 프로그램명·경로가 포함된 fixture로 마스킹 결과를 검토한다.
5. AI 답변이 원본 metric key·시각·프로세스를 인용하게 하고 사람이 Argus 화면에서 재확인한다.

[agent-desktop이 접근성 트리와 snapshot ref로 실행 대상을 고정한 방식](/posts/agent-desktop-accessibility-automation/)처럼, AI 진단도 자연어 결론보다 원본 관측값으로 돌아갈 수 있어야 한다. 읽기 전용은 변경 위험을 낮출 뿐, 잘못된 원인 추론이나 외부 전송 위험을 없애지는 않는다.

<img src="https://heracles-jo.github.io/assets/img/posts/argus-windows-task-manager-observability/decision-gates.svg" alt="Argus 도입 전 이력 완전성, 성능 부하, 특권과 복구, MCP 개인정보를 검증하는 네 개의 승격 게이트" width="1200" height="760" loading="lazy">
_그림 2. 작업 관리자 대체 여부는 UI 선호가 아니라 이력 손실, 상주 부하, 특권 복구, 데이터 반출을 각각 통과시켜 결정한다._

## 대체보다 병행 도입이 안전한 이유

Argus, 기본 작업 관리자, Process Explorer·Process Monitor는 완전한 대체 관계가 아니다. 기본 작업 관리자는 모든 Windows 장비에 있고 복구 상황에서도 접근하기 쉽다. Argus는 일상적인 실시간 화면과 과거 이력을 연결하는 데 강하다. Sysinternals 계열은 프로세스 트리, 서명, 핸들, 파일·레지스트리 이벤트처럼 더 깊은 조사에 적합하다. [RAD Debugger로 네이티브 크래시와 기호를 추적하는 작업](/posts/rad-debugger-native-debugging/)도 별도의 디버깅 증거가 필요하다.

현실적인 운영 순서는 다음과 같다.

- **1단계, 일반 권한 병행**: 작업 관리자 대체·커널 센서·MCP를 끄고 실시간 화면과 이력만 사용한다.
- **2단계, 이력 검증**: 실제 장애 fixture로 누락률, 저장량, 조회 지연과 30일 보존을 측정한다.
- **3단계, 제한된 특권**: 서비스 작업이나 센서가 꼭 필요한 장비에서만 설치형 특권 서비스를 켠다.
- **4단계, AI 보조**: 승인된 클라이언트에 읽기 전용 MCP를 연결하고 외부 전송 정책을 적용한다.
- **5단계, 선택적 대체**: 복구 절차와 보안 제품 예외가 검증된 뒤에만 `Ctrl+Shift+Esc` 기본 대상을 바꾼다.

Argus는 0.x 단계지만 성능 측정 조건, 알려진 제한, 개인정보 처리와 권한 경계를 비교적 구체적으로 문서화한다. 반면 빠른 개발 속도와 최근 릴리스의 작업 표시줄·설정 저장 수정은 Windows 빌드 변화와 로컬 상태 파일이 실제 회귀 지점임을 보여 준다. 도입 판단은 star 수나 UI 반응성보다 **간헐적 장애를 재구성하는 데 필요한 데이터가 남는가, 그리고 그 데이터를 얻기 위해 추가한 권한·드라이버·AI 연결을 안전하게 되돌릴 수 있는가**에 달려 있다.

## 1차 자료

- [Argus 공식 저장소와 README](https://github.com/Ray-lea/Argus)
- [Argus 아키텍처와 데이터 흐름](https://github.com/Ray-lea/Argus/blob/main/docs/architecture/README.md)
- [Windows 작업 관리자 비교와 측정 조건](https://github.com/Ray-lea/Argus/blob/main/docs/start/comparison.md)
- [이력 저장 범위와 알려진 제한](https://github.com/Ray-lea/Argus/blob/main/docs/known-issues.md)
- [AI 접근의 named pipe·MCP 도구·제외 데이터](https://github.com/Ray-lea/Argus/blob/main/docs/guide/settings/ai-access.md)
- [설치·업데이트·특권 서비스 복구 지침](https://github.com/Ray-lea/Argus/blob/main/docs/start/install.md)
- [개인정보 정책과 외부 연결](https://github.com/Ray-lea/Argus/blob/main/PRIVACY.md)
- [`v0.9.1` 릴리스](https://github.com/Ray-lea/Argus/releases/tag/v0.9.1)
- [AGPL-3.0-or-later LICENSE](https://github.com/Ray-lea/Argus/blob/main/LICENSE)

기능, 릴리스, 저장소 활동과 Trending 수치는 2026년 12월 21일 KST 공개 자료 스냅샷이다. 실제 도입 전에는 고정한 Argus 버전, Windows 빌드, 보안 제품과 하드웨어 조합으로 다시 검증해야 한다.
