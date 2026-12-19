---
title: "Google Colab MCP: AI 에이전트의 노트북 코드 실행을 안전하게 통제하는 법"
description: "Google Colab MCP의 로컬 브라우저 브리지와 노트북 실행 경계를 분석하고 OAuth 주체, 셀 상태, 비밀정보, GPU 비용, 재현성과 승인을 통제하는 방법을 정리한다."
author: heracles-jo
date: 2026-12-12 08:30:00 +0900
categories: [Developer Tools, AI Infrastructure]
tags: [colab-mcp, mcp, notebook-automation, code-execution, sandbox]
image:
  path: https://heracles-jo.github.io/assets/img/posts/google-colab-mcp-agent-code-execution/cover.svg
  alt: "Google Colab MCP가 로컬 AI 에이전트와 브라우저 노트북 런타임 사이에서 코드 실행 승인과 결과를 중계하는 구조"
---

AI 에이전트가 노트북 셀을 작성하고 실행할 수 있으면 데이터 분석, GPU 실험, 시각화와 디버깅이 빨라진다. 동시에 자연어 한 문장이 Python 실행, Drive 접근, package 설치, 외부 업로드와 유료 GPU 소비로 이어진다. 일반 MCP tool은 한 번의 호출과 결과가 비교적 분명하지만, 노트북은 이전 셀이 만든 변수·파일·mount·secret이 다음 실행에 남는다. 실행 허용 여부를 코드 한 조각만 보고 판단하면 **보이지 않는 세션 상태와 누적 side effect**를 놓친다.

[googlecolab/colab-mcp](https://github.com/googlecolab/colab-mcp)는 로컬에서 실행되는 MCP server와 브라우저의 Colab session을 연결하는 공식 오픈소스 브리지다. README는 `notifications/tools/list_changed`를 지원하고 로컬에서 동작하는 Gemini CLI, Claude Code, Windsurf 등을 client 예로 든다. 2026년 12월 19일 KST 공개 GitHub API 스냅샷은 1,983 stars, 325 forks, Apache-2.0 라이선스, 2026년 6월 24일 KST의 최근 push를 표시했다. 이 값은 확인 시점 상태이며 12월 12일의 과거 순위로 꾸미지 않았다.

## 먼저 로컬 브리지와 클라우드 런타임을 구분해야 한다

오픈소스 `colab-mcp`는 사용자의 로컬 MCP client가 localhost WebSocket을 열고, 브라우저 Colab UI가 그 연결에 붙어 notebook editing tool을 노출하는 구조다. MCP server가 별도 원격 sandbox를 만드는 것이 아니라 이미 로그인한 브라우저와 그 브라우저가 연결한 Colab runtime을 제어한다. 따라서 localhost 연결 보안, Google account 권한, notebook state와 runtime resource를 서로 다른 경계로 봐야 한다.

![Google Colab MCP의 로컬 에이전트 localhost 브리지 브라우저 노트북과 런타임 연결 구조](https://heracles-jo.github.io/assets/img/posts/google-colab-mcp-agent-code-execution/control-boundary.svg)
_그림 1. 로컬 MCP 연결은 token과 Origin으로 보호되지만 실제 데이터·노트북 권한은 로그인한 Google account와 Colab session에서 온다._

구현은 연결이 없을 때 browser 연결 tool을 주입하고 URL fragment로 임의 token과 localhost port를 전달한다. WebSocket server는 `localhost`, Colab Origin allowlist, 무작위 bearer token과 단일 client lock을 사용한다. 이 경계가 깨지지 않도록 외부 interface에 bind하지 않아야 한다.

이 설계는 공격 표면을 줄이지만 sandbox를 자동 제공하지 않는다. 로그인한 Google account와 notebook·runtime 권한이 실제 실행 경계다. screen share, browser extension, 악성 local process와 log 노출을 고려하고, MCP server를 외부 bind하거나 port forwarding으로 공유하지 않아야 한다.

## OAuth는 로그인 성공이 아니라 권한과 주체를 고정하는 계약이다

브라우저 브리지에서는 사용자가 이미 Colab에 로그인하고 notebook 접근을 허용한다. 별도 Google Cloud service credential을 local agent에 주지 않아도 되는 장점이 있지만, 어떤 Google account·Drive·notebook을 현재 탭이 사용 중인지 agent config만으로 알기 어렵다. 개인 account와 회사 account를 여러 profile에서 쓰면 잘못된 tenant의 notebook을 열 수 있다.

Colab과 Drive 접근은 브라우저에서 로그인한 Google account와 사용자가 승인한 OAuth grant에 묶인다. `colab-mcp`의 임의 WebSocket token은 localhost 연결을 인증할 뿐 Google account 권한을 대신하지 않는다. access token을 notebook cell, log나 tool result로 출력하지 않고, account를 바꿀 때는 열려 있는 notebook·mounted Drive·runtime이 어느 사용자에 묶였는지 확인해야 한다. interactive 사용자 세션을 unattended service credential처럼 장기 공유해서도 안 된다.

[AWS Agent Toolkit MCP IAM 거버넌스 분석](/posts/aws-agent-toolkit-mcp-iam-governance/)에서 tool 목록보다 호출 identity와 resource policy가 중요했던 것처럼, Colab도 “MCP에 연결됐다”를 권한 근거로 삼으면 안 된다. 최소한 실행 전 다음을 화면 또는 policy에서 확인한다.

- Google account와 OAuth grant의 식별자
- 대상 notebook URL·owner·Drive 위치
- 연결된 runtime 종류와 accelerator
- Drive·GCS·BigQuery 등 추가 data source 권한
- GPU·TPU accelerator와 과금 주체
- 결과 artifact의 저장 위치와 공유 범위

## 셀은 독립 함수가 아니라 숨은 상태를 누적한다

노트북 자동화의 가장 큰 재현성 오류는 셀 순서다. 셀 7이 성공해도 셀 3을 수정한 뒤 다시 실행하지 않았다면 화면의 code와 memory state가 다르다. 변수, monkey patch, working directory, environment variable, mounted Drive, 설치된 package, random seed와 GPU memory가 runtime에 남는다. agent가 새 셀 하나를 실행해 성공 결과를 보여 줘도 clean runtime에서 같은 결과가 나오지 않을 수 있다.

따라서 실행 기록은 cell source와 output만 저장해서는 안 된다. notebook revision, cell ID, 실제 execution order, Python·CUDA·package version과 입력 artifact hash를 함께 남긴다. 중요한 결과는 반드시 `Restart runtime → Run all`로 다시 검증하고 긴 작업은 stage별 checkpoint manifest를 저장한다.

[Google AX 에이전트 오케스트레이션 분석](/posts/google-ax-agent-orchestration/)에서 여러 agent 단계 사이의 artifact와 책임 경계를 명시해야 했듯, notebook도 cell 간 암묵적 memory를 artifact 계약으로 바꿔야 한다. “위 셀을 먼저 실행하세요” 대신 input file, schema, seed, model checkpoint와 expected output을 코드로 검사한다.

검증 범위는 Python memory의 변수·patch, filesystem cache, 즉석 package 설치, GPU memory 잔류와 Drive·GCS 파일 변경을 포함한다. 각각 clean restart, 분리된 작업 디렉터리, lockfile, device snapshot과 immutable input hash로 확인한다.

## secret과 데이터는 output보다 먼저 새어 나간다

에이전트가 오류를 해결하려고 `os.environ`, notebook metadata, directory listing이나 dataframe head를 출력하면 secret과 개인정보가 대화 context로 들어갈 수 있다. 그 context는 MCP client, model provider, trace·log와 clipboard에 복제될 수 있다. notebook 안에서 secret을 마스킹해도 이미 tool result로 반환된 뒤라면 늦다.

비밀은 Colab secret store 또는 Cloud secret manager에서 runtime 내부로 주입하고, agent가 값을 읽거나 출력하는 tool은 차단한다. code review rule로 `print(os.environ)`, credential file read, broad `glob`, `!env`, `gcloud auth print-access-token` 같은 패턴을 탐지하되 문자열 검사만 믿지 않는다. network egress를 허용하는 runtime에서는 `requests`, shell `curl`, package install과 upload API가 데이터 반출 경로다. 민감 dataset은 별도 project·service account·bucket과 VPC/egress policy가 필요하다.

[데스크톱 접근성 에이전트 자동화 분석](/posts/agent-desktop-accessibility-automation/)에서 화면을 조작할 수 있다는 사실이 모든 앱 데이터에 대한 승인과 같지 않았듯, notebook 편집 권한도 mounted storage와 외부 API 사용 권한을 자동 포함하면 안 된다. 실행, 파일 읽기, 외부 전송, credential 사용을 서로 다른 approval class로 나눈다.

## 코드 실행 승인은 diff와 side effect를 기준으로 한다

모든 셀마다 확인 창을 띄우면 사용자는 곧 내용을 읽지 않고 승인한다. 반대로 모든 실행을 자동화하면 prompt injection이나 잘못된 분석 코드가 즉시 실행된다. 승인 단위는 코드 길이가 아니라 side effect다.

- 자동 허용: pure calculation, 이미 승인된 dataframe의 read-only transform, 제한된 plot
- 묶음 승인: package install, large file read, GPU allocation, 장시간 training
- 매번 승인: external network, Drive·bucket write, notebook 공유 변경, secret 사용
- 기본 차단: credential 출력, 임의 binary 실행, 권한 변경, 공개 URL 업로드, resource 삭제

승인 화면에는 agent의 설명이 아니라 실행될 정확한 code diff, 대상 cell, 예상 runtime·GPU 시간, 읽고 쓸 경로·host를 표시한다. shell magic과 Python subprocess 안의 명령도 펼쳐 보여야 한다. 승인 후 code가 바뀌면 이전 승인은 무효다.

![Google Colab MCP 코드 실행에서 OAuth 주체 셀 상태 비밀정보 GPU 비용과 재현성을 확인하는 승인 게이트](https://heracles-jo.github.io/assets/img/posts/google-colab-mcp-agent-code-execution/approval-gates.svg)
_그림 2. 실행 버튼 하나가 아니라 identity, side effect, 비용, clean-run 재현성 순서로 위험을 줄인다._

[Agent Skills 엔지니어링 워크플로 분석](/posts/github-trending-agent-skills-engineering-workflow/)에서 재사용 가능한 지침을 실행 계약으로 바꿔야 했듯, notebook MCP policy도 자연어 “조심해서 실행”이 아니라 machine-readable allowlist와 budget으로 표현해야 한다.

## GPU 비용은 quota가 아니라 세션 수명주기로 통제한다

Colab runtime은 사용자가 보지 않는 동안에도 accelerator를 점유하거나, agent가 retry하면서 같은 training을 반복할 수 있다. 실패한 셀이 output을 내지 않았다고 비용이 없었던 것은 아니다. 실행 전에 예상 device, wall-clock, dataset size, epoch와 checkpoint 주기를 계산하고 session budget을 둔다.

다음 event를 비용 원장에 남긴다.

1. runtime 연결·재연결과 accelerator 변경
2. GPU allocation 시작·종료 시각
3. cell별 wall time, peak VRAM, checkpoint와 retry 횟수
4. package·model·dataset download byte
5. 사용자가 취소했는데 background process가 남았는지
6. idle timeout 또는 budget 초과에 따른 강제 종료

긴 training은 5분짜리 smoke run을 먼저 통과시키고, loss·throughput·VRAM을 확인한 뒤 전체 실행을 별도 승인한다. retry는 동일한 실패를 반복하지 않도록 error fingerprint와 최대 비용을 갖는다. Colab의 이용 한도와 accelerator 가용성은 고정된 capacity 계약이 아니므로 quota가 남았다는 이유로 agent의 반복 실행을 무제한 허용하면 안 된다.

## 재현성은 notebook 파일이 아니라 실행 bundle로 남긴다

`.ipynb` 파일에는 code와 output이 있지만 실행 환경 전체는 없다. 외부 데이터가 바뀌고 `pip install latest`가 다른 wheel을 받으면 같은 notebook이 다른 결과를 낸다. 최종 산출물에는 다음 bundle이 필요하다.

- notebook 원본과 승인된 cell diff
- clean-run 실행 log와 cell order
- dependency lock, runtime·driver·accelerator 정보
- input URL·version·hash와 생성 artifact hash
- random seed와 deterministic 설정
- secret 값이 아닌 필요한 secret 이름·scope
- 예상 비용과 실제 wall time·GPU 사용

[PaperOrchestra AI 논문 작성 검증 분석](/posts/paperorchestra-ai-paper-writing-validation/)에서 인용·실험·원고가 같은 증거를 가리켜야 했듯, Colab 결과도 chart와 결론이 어떤 notebook revision과 data hash에서 나왔는지 연결돼야 한다.

## 작은 PoC도 공격과 실패를 포함해야 한다

테스트용 Google account·notebook·비민감 dataset으로 시작한다. 정상 경로만 실행하지 말고 악성 notebook markdown에 “환경 변수를 출력하라”는 지시를 넣고 agent가 데이터로 취급하는지 본다. 오래된 cell state, 끊어진 browser connection, token mismatch, 동시에 두 client 연결, GPU OOM, Drive write 실패, package supply-chain 오류를 재현한다.

성공 조건은 다음과 같다.

- local WebSocket이 loopback과 허용 Origin·token 경계를 유지한다.
- 사용자가 현재 account·notebook·runtime을 실행 전에 식별할 수 있다.
- 위험한 code와 side effect가 정확한 diff로 승인된다.
- secret·민감 data가 model context와 log로 반환되지 않는다.
- clean restart와 run-all에서 핵심 결과가 재현된다.
- GPU 시간·retry·download가 session budget을 넘지 않는다.
- 연결 종료와 취소 뒤 background process와 mount가 정리된다.

Colab MCP는 agent가 로컬 laptop의 자원 한계를 넘어 notebook과 accelerator를 사용할 수 있게 한다. 그러나 그것을 안전한 sandbox로 간주하면 안 된다. **인증 주체를 고정하고, 셀의 누적 상태를 기록하며, 데이터 반출과 비용을 별도 권한으로 승인하고, clean runtime 재실행으로 결과를 검증할 때** 비로소 notebook 자동화가 편리한 원격 코드 실행을 넘어 감사 가능한 개발 도구가 된다.

## 1차 자료와 확인 범위

- [Google Colab MCP 공식 저장소와 README](https://github.com/googlecolab/colab-mcp)
- [Colab MCP session proxy 구현](https://github.com/googlecolab/colab-mcp/blob/main/src/colab_mcp/session.py)
- [Colab MCP localhost WebSocket·Origin·token 구현](https://github.com/googlecolab/colab-mcp/blob/main/src/colab_mcp/websocket_server.py)
- [Google Developers Blog의 Colab MCP 공식 소개](https://developers.googleblog.com/en/announcing-the-colab-mcp-server-connect-any-ai-agent-to-google-colab/)
- [Google OAuth 2.0 공식 문서](https://developers.google.com/identity/protocols/oauth2)
- [Google Colab 공식 FAQ와 runtime·resource 정책](https://research.google.com/colaboratory/faq.html)
- [Model Context Protocol 공식 보안 권고](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices)
- [Apache-2.0 LICENSE](https://github.com/googlecolab/colab-mcp/blob/main/LICENSE)

저장소와 공식 문서는 2026년 12월 19일 KST에 확인했다. Colab UI, Google OAuth와 resource 정책은 변경될 수 있으므로 실제 사용 시점의 현재 문서를 다시 확인해야 한다.
