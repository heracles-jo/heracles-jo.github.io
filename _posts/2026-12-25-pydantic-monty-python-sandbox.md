---
title: "Pydantic Monty Python 샌드박스: AI 코드 실행 검증 기준"
description: "Monty의 언어 수준 capability, host function, mount, 자원 제한과 snapshot 구조를 분석하고 컨테이너·MicroVM 대신 쓸 수 있는 범위와 PoC 기준을 정리한다."
author: heracles-jo
date: 2026-12-25 08:05:00 +0900
categories: [AI Infrastructure, Security]
tags: [pydantic-monty, python-sandbox, ai-code-execution, capability-security, agent-runtime]
image:
  path: https://heracles-jo.github.io/assets/img/posts/pydantic-monty-python-sandbox/cover.svg
  alt: "Pydantic Monty로 AI 생성 Python 코드의 capability와 자원 한계를 검증하는 구조"
---

LLM이 짧은 Python 코드를 만들어 계산하고 결과를 다시 추론에 쓰는 패턴은 에이전트 제품의 기본 구성에 가까워졌다. 데이터 정리, JSON 변환, 수식 계산처럼 작은 작업에도 매번 컨테이너나 MicroVM을 시작하면 지연과 운영 비용이 커진다. 반대로 애플리케이션 프로세스에서 `exec()`를 호출하면 모델이 만든 코드에 파일, 환경 변수, 네트워크와 프로세스 권한을 그대로 넘기는 셈이다.

[pydantic/monty](https://github.com/pydantic/monty)는 이 사이를 **언어 수준 Python 샌드박스**로 푼다. Rust로 별도 Python 인터프리터를 구현하고, sandbox code가 파일 읽기나 socket 생성 같은 호스트 연산을 표현할 수 없게 만든다. 필요한 외부 기능만 host function, host object, mount로 주입한다. 일반적인 OS 샌드박스가 위험한 연산을 syscall 경계에서 차단한다면 Monty는 그 연산 자체를 기본 어휘에서 제외하는 접근이다.

이 구조의 장점은 빠른 checkout과 좁은 권한 표면이다. 하지만 “Rust로 썼으니 안전하다”거나 “컨테이너를 대체한다”는 결론은 틀리다. Monty 공식 보안 문서도 언어 수준 샌드박스이며 OS 수준 격리가 아니라고 명시한다. host callback은 애플리케이션의 전체 권한으로 실행되고, 지원하는 Python은 부분 집합이며, 자원 제한도 기본적으로 모두 켜져 있지 않다. **Monty의 도입 가치는 낮은 지연이 아니라 작은 계산 작업에 필요한 capability만 정확히 정의할 수 있을 때 생긴다.**

2026년 12월 25일 08:15 KST 전후 GitHub Trending daily에서 Monty는 `124 stars today`로 표시됐다. 같은 시점 [GitHub API 저장소 메타데이터](https://api.github.com/repos/pydantic/monty)는 9,841 stars, 582 forks, MIT 라이선스와 12월 24일까지 이어진 push 활동을 보여 줬다. 최신 정식 릴리스는 2026년 11월 24일 공개된 v1.7.0이며, 이후 main에도 Python 의미 동등성과 wire protocol 관련 수정이 이어지고 있었다. 이 수치는 관심도와 개발 활동의 시점별 스냅샷이지 샌드박스 탈출이 없거나 특정 workload에 적합하다는 보증이 아니다. 이번 실행에서는 Search Console·Analytics 데이터에 접근하지 못했으므로 검색어·유입 수치를 선정 근거로 사용하지 않았다.

## 후보 비교: 격리 제품보다 언어 capability의 빈칸을 골랐다

기존 글의 제목, description, 저장소 링크와 중심 논지를 대조했다. [CubeSandbox의 MicroVM 실행 격리](/posts/github-trending-cubesandbox-microvm-ai-sandbox/)는 KVM, egress proxy, 제어 평면과 멀티노드 운영을 다뤘고, [OpenShell 정책 런타임](/posts/openshell-agent-policy-runtime/)은 커널·네트워크·자격증명 정책을 중심으로 분석했다. Monty의 별도 검색 의도는 **작은 Python 계산을 위해 전체 OS를 격리하지 않고, 언어에 존재하는 capability 자체를 줄이는 방법과 그 한계**다.

| 후보 | 확인 시점 신호 | 중복·검색 의도·장기 가치 판단 |
|---|---:|---|
| [pydantic/monty](https://github.com/pydantic/monty) | daily 124, API 9,841 stars, MIT, v1.7.0 | 언어 수준 capability sandbox와 interpreter snapshot이라는 독립 의도가 있어 선택했다. |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | daily 1,654, API 12,239 stars, Apache-2.0, v0.0.2 | desktop·browser·terminal computer-use는 기존 CUA 평가와 데스크톱 자동화 글의 실행·격리 의도와 가깝다. |
| [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | daily 429, API 8,343 stars, Apache-2.0, v0.0.84 | filesystem·network를 OS 수준에서 제한하는 주제는 OpenShell·CubeSandbox 클러스터와 중복 밀도가 높다. |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | daily 80, API 65,770 stars, v1.115.0 | 범용 AI gateway는 장기 가치가 크지만 Switchyard의 LLM 라우팅·비용·거버넌스 검색 의도와 직접 경쟁한다. |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | daily 378, API 14,143 stars, MIT, desktop_v2.0.21 | local-first 회의 기록은 기존 Meetily 로컬 회의 지식 파이프라인과 중심 논지가 겹친다. |

Monty가 Trending에 오른 사실보다 중요한 신호는 AI 코드 실행이 “어떤 격리 제품을 띄울 것인가”에서 “코드가 애초에 어떤 연산을 표현할 수 있어야 하는가”까지 내려가고 있다는 점이다. 모든 작업에 강한 VM을 쓰는 방식과 모든 코드를 애플리케이션 안에서 실행하는 방식 사이에, 제한된 언어 런타임이라는 선택지가 생긴다.

## 기본 권한이 없다는 말은 deny list가 비어 있다는 뜻이 아니다

Monty의 핵심은 ambient authority가 없다는 것이다. mount와 host function을 주지 않은 session에는 host 파일시스템, 환경 변수, socket, subprocess, native FFI가 존재하지 않는다. 위험한 API를 이름으로 찾아 차단하는 것이 아니라 interpreter가 그런 연산을 구현하지 않는다. 기본적으로 sandbox code가 아는 것은 자신의 heap, 제한된 builtin과 표준 라이브러리, 입력값뿐이다.

예외도 정확히 봐야 한다. 공식 문서는 wall clock과 worker OS entropy를 기본 예외로 설명한다. 재현 가능한 실행이 필요하면 clock을 고정하고 random seed를 명시해야 한다. 또한 Python·JavaScript의 일반 API는 session을 별도 `monty` worker subprocess에서 실행해 panic이나 abort가 host process를 바로 종료하지 않게 한다. Rust의 in-process crate는 언어 접근 통제는 유지하지만 crash isolation이 약하므로 비신뢰 코드에는 subprocess pool이 권장된다.

<img src="https://heracles-jo.github.io/assets/img/posts/pydantic-monty-python-sandbox/architecture.svg" alt="Monty worker가 모델 생성 Python과 host function, object, mount, snapshot을 capability 경계로 연결하는 구조" width="1200" height="760" loading="lazy">
_그림 1. Monty는 host 연산을 직접 호출하지 않고 suspension에서 멈춘다. 실제 보안 강도는 interpreter뿐 아니라 host가 어떤 capability를 어떤 검증과 함께 돌려주는지에 달려 있다._

이 구조는 [Google Colab MCP의 에이전트 코드 실행](/posts/google-colab-mcp-agent-code-execution/)과 목적이 다르다. Colab은 완전한 notebook runtime, GPU와 외부 패키지를 제공하는 대신 OAuth 주체, 셀 상태, 비밀정보와 비용 통제가 중요하다. Monty는 그보다 훨씬 작은 계산을 전제로 Python 기능과 외부 접근을 의도적으로 줄인다. `numpy`, 임의 pip 설치, browser automation, shell toolchain이 필요하다면 Monty를 억지로 확장하기보다 별도 container·VM runtime으로 라우팅하는 편이 맞다.

## host function이 편리해질수록 샌드박스 경계는 다시 넓어진다

sandbox code가 정의하지 않은 이름을 읽으면 Monty는 execution을 suspend하고 host의 `external_lookup`에서 이름을 찾는다. callable이면 host function으로 실행하고 결과만 sandbox에 돌려준다. 이 방식은 `get_price(sku)`, `lookup_customer(id)`, `calculate_tax(region, amount)`처럼 좁은 업무 API를 만들기 좋다.

문제는 host function이 애플리케이션 프로세스의 권한으로 실행된다는 점이다. `read_customer(id)`는 제한된 도구가 될 수 있지만 `read_file(path)`는 파일시스템 전체가 되고, `fetch(url)`은 SSRF와 데이터 유출 경로가 되며, `run(command)`은 사실상 shell 권한이다. Monty가 callback 인자의 의미까지 안전하게 만들지는 않는다.

실무에서는 host function을 다음 원칙으로 설계해야 한다.

- 경로·URL·SQL·shell string을 그대로 받는 범용 함수를 피하고 도메인 동작을 함수 이름과 schema에 고정한다.
- object를 노출할 때 attribute와 method allowlist를 기본 거부로 시작한다.
- callback별 timeout, rate limit, 출력 크기, idempotency와 audit event를 둔다.
- read와 write tool을 분리하고 write는 승인, transaction 또는 shadow target 뒤에 둔다.
- sandbox가 보낸 중첩 객체와 문자열을 신뢰하지 않고 host 입력 검증을 다시 수행한다.
- 외부 호출 실패를 Python 예외 하나로 뭉개지 말고 정책 거부, timeout, upstream 오류를 구분한다.

[Context Mode의 MCP 실행 경계](/posts/context-mode-agent-context-optimization/)에서도 “sandbox”라는 이름이 OS 격리를 뜻하지 않았다. Monty는 그보다 구조적으로 강한 언어 경계를 제공하지만, host function을 넓게 만들면 같은 실수를 반복할 수 있다. capability architecture는 권한을 없애는 마법이 아니라 **권한이 생기는 지점을 적게 만들고 검토 가능하게 만드는 설계**다.

## mount는 경로 문자열 검사보다 강하지만 쓰기 모드는 여전히 위험하다

Monty의 실제 host directory 접근은 `MountDir`로 명시적으로 주입한다. virtual path와 host directory를 연결하고 `read-only`, `read-write`, `overlay` 세 모드를 제공한다. 기본 overlay는 host 파일을 읽되 변경은 memory에만 보관하고 feed가 끝나면 버린다. 생성 코드의 중간 산출물을 확인하는 작업에는 read-write보다 안전한 기본값이다.

경계 구현도 단순한 문자열 prefix 비교가 아니다. mount 시 directory descriptor를 열고 모든 연산을 그 descriptor에 상대적으로 수행한다. virtual namespace에서 `..`와 `.`을 정리하고, absolute symlink와 null byte를 거부하며, sandbox에는 host path 대신 virtual path만 돌려준다. 서로 겹치는 host directory를 다른 권한으로 동시에 mount하는 것도 차단한다. 이런 구조는 직접 만든 `read_file(path)` callback보다 path traversal과 race에 강하다.

그러나 mount를 썼다고 host 측 위험이 사라지지는 않는다.

- `read-write`로 생성된 Python·설정 파일을 host가 import하거나 실행하면 코드 주입으로 이어질 수 있다.
- mount I/O는 sandbox execution clock이 멈춘 host 구간에서 처리되므로 stalled NFS·FUSE가 feed를 오래 붙잡을 수 있다.
- cancellation 뒤에도 진행 중인 write·rename·delete가 끝날 수 있어 side effect ledger가 필요하다.
- overlay와 in-memory file은 worker의 `max_memory`가 아니라 별도 host-side limit을 사용한다.
- mounted module import는 sandbox code로 실행되므로 입력 파일과 executable module 경계를 나눠야 한다.

따라서 일반적인 분석 작업은 read-only input과 overlay output으로 시작하고, 검증된 결과만 host가 별도 경로로 복사하는 방식이 안전하다. read-write mount는 코드·config·import path와 완전히 분리된 전용 directory에서만 허용한다.

## 자원 제한은 설정하지 않으면 대부분 무제한이다

공식 README의 빠른 checkout 수치만 보면 작은 코드 실행에 이상적으로 보이지만, 운영 안전성은 기본값이 아니라 설정에서 나온다. `max_memory`, `max_feed_duration_secs`, `max_turn_duration_secs`, `max_total_sleep_secs`의 기본값은 제한 없음이다. recursion과 suspension 제한은 기본값이 있지만 전체 session 수명과 host callback 비용까지 자동으로 묶어 주지는 않는다.

특히 네 가지 함정이 중요하다.

1. **feed 실행 시간과 wall time은 다르다.** host function이나 mount I/O를 기다리는 동안 sandbox duration clock은 멈춘다. callback별 deadline이 없으면 전체 요청은 계속 늘어질 수 있다.
2. **turn timeout은 빠른 callback 반복으로 재시작될 수 있다.** 전체 feed 시간과 suspension 수를 함께 제한해야 한다.
3. **memory limit은 worker allocator 요청량이지 process RSS가 아니다.** stack, fragmentation, host object, callback 결과와 protocol 변환은 별도 headroom이 필요하다.
4. **memory·time limit이 발생한 session은 버린다.** 공식 문서는 limit 뒤 heap state와 reference count를 보장하지 않으므로 다음 feed를 계속 보내면 안 된다고 명시한다.

worker 재사용에도 신뢰 경계가 있다. local pool은 기본적으로 worker를 여러 checkout에서 재사용한 뒤 교체한다. 서로 신뢰하지 않는 tenant가 같은 worker를 순차 사용한다면 `max_checkouts_per_worker=1`에 해당하는 fresh worker 정책을 검토해야 한다. protocol frame도 worker가 compromised될 수 있다는 전제로 untrusted input처럼 decode하지만, 그것이 session 간 데이터 잔존 가능성을 무시해도 된다는 뜻은 아니다.

## 부분 Python은 보안 기능이면서 가장 큰 제품 제약이다

Monty는 CPython을 그대로 감싼 것이 아니라 Python 3.15 문법과 동작의 부분 집합을 구현한다. 제한된 표준 라이브러리와 class·async·filesystem 의미를 계속 확장하고 있지만, third-party package와 C extension을 자유롭게 가져오는 runtime은 아니다. 이 제약 덕분에 FFI와 ambient host 접근을 제거할 수 있지만, 모델이 일반 Python을 작성한다고 가정한 prompt와 평가에서는 호환성 실패가 발생한다.

도입 전에 “샌드박스가 실행됐다”가 아니라 업무 corpus에서 의미가 같은지 확인해야 한다.

- 과거 agent trajectory에서 생성된 Python snippet을 수집해 compile·runtime 성공률을 측정한다.
- 같은 입력을 CPython과 Monty에 실행하고 결과값, 예외 유형, stdout과 side effect를 비교한다.
- 지원하지 않는 package·language feature를 분류해 prompt로 회피 가능한지 본다.
- datetime, random, float, Unicode, JSON, regex, iteration처럼 미묘한 의미 차이를 golden test로 고정한다.
- 지원하지 않는 코드가 조용히 다른 결과를 내기보다 명시적으로 실패하는지 확인한다.

이 검증 없이 모델에게 “Python을 작성하라”고만 지시하면 agent는 익숙한 package와 기능을 반복 선택하고, runtime 오류를 고치느라 token과 latency를 소비한다. language subset은 문서가 아니라 model prompt, tool description과 evaluator가 함께 알아야 하는 실행 계약이다.

## snapshot은 승인 워크플로를 단순화하지만 신뢰할 수 없는 직렬화 포맷이다

Monty는 host function이나 OS call 직전에 execution을 멈추고 interpreter heap과 paused call stack을 snapshot으로 저장할 수 있다. live file descriptor, socket, thread를 sandbox가 갖지 않기 때문에 전체 VM memory가 아니라 interpreter state만 직렬화한다. 이 기능은 민감한 write tool 앞에서 사람 승인을 기다리거나, 같은 상태에서 여러 결과를 fork하거나, 배포 중 다른 worker에서 실행을 이어 가는 데 유용하다.

[Harness²의 재귀 에이전트 실험](/posts/harness2-recursive-agent-harnessing/)에서 candidate마다 독립 workspace와 side effect ledger가 필요했던 것처럼, Monty snapshot도 branch 실행을 싸게 만드는 만큼 중복 side effect를 조심해야 한다. host가 callback을 처리하던 중 snapshot을 저장했다가 복원하면 같은 호출이 다시 전달될 수 있다. callback을 idempotent하게 만들거나 run ID와 idempotency key로 중복 실행을 막아야 한다.

더 중요한 경계는 snapshot 자체다. 공식 문서는 snapshot을 인증하지 않고 완전한 유효성도 검증하지 않으므로, 신뢰할 수 있는 producer가 만든 수정되지 않은 bytes만 복원하라고 경고한다. 외부 storage나 queue를 거친다면 MAC 또는 서명으로 provenance와 integrity를 검증해야 한다. 단순 checksum은 공격자가 bytes와 함께 바꿀 수 있어 인증이 아니다.

복원할 때도 host capability가 자동으로 따라오지 않는다. mount path, external module, host object instance와 OS policy는 restoring checkout에서 다시 정의된다. 이것은 좋은 보안 경계지만 운영자가 “이전과 같은 session”이라고 오해하기 쉽다. snapshot metadata에 runtime version, dump version, source hash, resource limits, capability manifest, mount identity와 생성 주체를 함께 기록해야 한다.

## Monty, container, MicroVM은 강도 순서가 아니라 작업 형태가 다르다

| 선택지 | 잘 맞는 작업 | 강점 | 핵심 한계 |
|---|---|---|---|
| Monty language sandbox | 계산·변환·정책 평가처럼 제한된 Python subset | 빠른 checkout, explicit capability, 작은 interpreter snapshot | 부분 Python, local host의 callback·worker 경계, OS 격리 아님 |
| WASI·제한 runtime | 비교적 넓은 언어 기능과 capability 기반 파일 접근 | portable runtime, preopen 기반 권한 | 패키지·C extension·startup과 embedding 복잡성 |
| container | full CPython, package 설치, 기존 toolchain | 생태계와 운영 도구가 성숙 | 공유 kernel, 이미지·daemon·egress 운영 필요 |
| MicroVM·sandbox service | 비신뢰 package, shell, browser, 멀티테넌트 실행 | 강한 OS 경계, 전체 환경 격리 | 시작 지연, 비용, 제어 평면과 snapshot 규모 |

Monty가 맞는 경우는 LLM이 작은 순수 계산을 자주 만들고, 필요한 외부 동작을 소수의 typed function으로 정의할 수 있으며, full CPython compatibility보다 지연과 권한 최소화가 중요한 경우다. 예를 들어 가격 계산, 표 변환, 규칙 평가, 구조화 데이터 집계, read-only 조회 결과의 후처리가 여기에 가깝다.

반대로 사용자가 임의 package를 설치해야 하거나 shell·compiler·browser·GPU가 필요하고, 고객별 강한 OS 경계가 요구되거나, 코드가 대규모 파일과 네트워크를 직접 다뤄야 한다면 container나 MicroVM이 중심이어야 한다. Monty worker를 MicroVM 안에 넣는 조합도 가능하지만, 그 경우 Monty는 빠른 capability interpreter이고 최종 격리는 VM이 담당한다. 둘을 대체 관계로만 볼 필요는 없다.

## PoC는 startup benchmark보다 권한과 의미 회귀를 먼저 본다

<img src="https://heracles-jo.github.io/assets/img/posts/pydantic-monty-python-sandbox/decision-gates.svg" alt="Monty 도입 전 언어 적합성, 권한, 자원 제한, snapshot, 장애 주입과 격리 수준을 검증하는 게이트" width="1200" height="760" loading="lazy">
_그림 2. subset 적합성과 capability 경계가 증명되지 않으면 낮은 지연은 제품 가치로 이어지지 않는다. 고위험 작업은 container·MicroVM 경로로 분리한다._

2주 PoC는 실제 agent 작업 한 종류와 read-only tool 두세 개로 제한하는 편이 좋다.

1. **업무 corpus 고정**: 최근 생성 코드 100~300개를 익명화해 CPython과 Monty의 compile·result·exception 차이를 기록한다.
2. **capability manifest 작성**: 입력값, host function, object method, mount, clock, entropy와 write 권한을 명시한다.
3. **기본 거부 확인**: `/etc`, 환경 변수, socket, process, 임의 import와 mount 밖 traversal이 실패하는지 공격 test로 확인한다.
4. **callback 검증**: URL, path, SQL-like string, 큰 argument, 중복 호출, timeout과 exception을 fuzzing한다.
5. **자원 한도 설정**: memory, feed·turn duration, suspensions, sleep, worker 수와 checkout당 worker 재사용 횟수를 정한다.
6. **장애 주입**: infinite loop, 큰 allocation, deep recursion, worker panic, stalled mount와 callback cancellation을 시험한다.
7. **snapshot 계약 검증**: 서명·버전·capability manifest를 확인하고 승인 전후 중복 side effect가 없는지 본다.
8. **비교 측정**: checkout P50/P95, 전체 요청 latency, callback 비중, 실패 유형, memory peak와 운영 복잡도를 container 기준선과 비교한다.

승격 기준도 평균 성공률 하나로 두지 않는다. mount 밖 접근이나 허용하지 않은 host method 호출은 0건이어야 한다. memory·time limit 뒤 session이 재사용되지 않아야 하고, unsupported Python이 오답 대신 명시적 오류로 분류돼야 한다. callback timeout과 write 승인 실패도 독립 metric으로 기록한다. full CPython fallback이 있다면 어떤 오류가 fallback을 허용하고 어떤 보안 오류는 즉시 중단하는지 구분한다.

Monty의 장기 가치는 모든 AI 코드를 하나의 샌드박스에서 처리하는 데 있지 않다. 작은 계산 작업에 full OS 권한을 주던 습관을 바꾸고, 모델이 사용할 수 있는 연산을 업무 capability 단위로 설계하게 만든다는 데 있다. 빠른 interpreter checkout과 작은 snapshot은 이 구조를 실용적으로 만드는 수단이다.

그 대신 host function, mount, resource limit와 snapshot provenance를 느슨하게 설계하면 권한은 다른 이름으로 다시 열린다. **언어 수준 샌드박스는 VM의 저렴한 복제품이 아니라, 제한된 Python으로 해결 가능한 작업을 골라 최소 capability를 증명하는 별도 실행 계층**이다. 이 경계를 지킬 수 있는 팀에게 Monty는 agent code mode의 지연과 비용을 줄일 수 있다. 지킬 수 없다면 더 무거운 container·MicroVM이 오히려 단순하고 안전한 선택이다.

## 1차 자료와 확인 범위

- [Pydantic Monty 공식 저장소와 README](https://github.com/pydantic/monty)
- [Monty security architecture](https://github.com/pydantic/monty/blob/main/docs/security/architecture.md)
- [Monty threat model](https://github.com/pydantic/monty/blob/main/docs/security/threat-model.md)
- [Resource limits](https://github.com/pydantic/monty/blob/main/docs/resource-limits.md)
- [Filesystem mounts and virtual paths](https://github.com/pydantic/monty/blob/main/docs/filesystem.md)
- [Host functions and safe tool surface](https://github.com/pydantic/monty/blob/main/docs/host-functions.md)
- [Interpreter snapshots](https://github.com/pydantic/monty/blob/main/docs/snapshots.md)
- [Container·WASI·Pyodide·sandbox service 비교](https://github.com/pydantic/monty/blob/main/docs/alternatives.md)
- [Monty v1.7.0 release](https://github.com/pydantic/monty/releases/tag/v1.7.0)
- [MIT LICENSE](https://github.com/pydantic/monty/blob/main/LICENSE)

저장소, 릴리스, 문서, GitHub Trending과 API 수치는 2026년 12월 25일 KST 공개 자료 스냅샷이다. 성능 수치는 공식 프로젝트의 특정 하드웨어·버전 측정이므로 실제 애플리케이션에서는 callback, mount, model-generated corpus와 격리 구성을 고정해 다시 측정해야 한다.