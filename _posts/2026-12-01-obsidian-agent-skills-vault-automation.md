---
title: "Obsidian AI 에이전트 스킬: Vault 자동화 안전 기준"
description: "Obsidian Skills의 Markdown·Bases·Canvas·CLI·Headless 계층을 분석하고, 노트 링크 손상·동기화 충돌·과도한 공개를 막는 자동화 검증 기준을 정리한다."
author: heracles-jo
date: 2026-12-01 08:45:00 +0900
categories: [Productivity, Developer Tools]
tags: [obsidian-skills, agent-skills, knowledge-management, markdown, local-first]
image:
  path: https://heracles-jo.github.io/assets/img/posts/obsidian-agent-skills-vault-automation/cover.svg
  alt: "Obsidian Vault를 AI 에이전트가 Markdown Bases Canvas CLI Headless 계층으로 다루는 구조"
---

AI 에이전트에게 개인 지식 베이스를 맡길 때 가장 먼저 생기는 문제는 글쓰기 품질이 아니다. 파일 이름을 바꿨는데 수백 개의 위키링크가 끊기거나, YAML 속성 한 줄이 잘못돼 프로젝트 보드에서 노트가 사라지거나, 공개 대상이 아닌 회의록이 배포 목록에 섞이는 문제가 더 비싸다. Markdown 파일은 사람이 읽을 수 있지만, Vault 전체는 링크·속성·첨부 파일·Canvas·동기화 설정이 얽힌 작은 데이터 시스템이다. 자연어 지시만으로 이 시스템을 안전하게 바꾸려면 문법 지식보다 **변경 범위, 검증 계약, 복구 경로**가 먼저 필요하다.

[obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)는 Obsidian이 공개한 Agent Skills 묶음이다. Obsidian Flavored Markdown, Bases, JSON Canvas, 데스크톱 CLI, Headless Sync·Publish, 웹 문서 추출과 템플릿 렌더링을 각각 별도 스킬로 제공한다. 2026년 12월 1일 08시 55분 KST 전후 [GitHub Trending weekly](https://github.com/trending?since=weekly)에는 `1,465 stars this week`로 표시됐다. [공식 저장소 메타데이터](https://github.com/obsidianmd/obsidian-skills) 확인 시점에는 55,339 stars, 3,930 forks, MIT 라이선스였고, [최신 릴리스 `1.2.3`](https://github.com/obsidianmd/obsidian-skills/releases/tag/1.2.3)은 11월 26일 KST에 게시됐다. 수치와 저장소 상태는 시점별 공개 스냅샷이며 자동화 정확도나 데이터 안전성을 보증하지 않는다. 이번 실행에서는 Search Console·Analytics의 실제 검색어와 노출 데이터에 접근하지 못했다.

## 후보 비교: 스킬 일반론이 아니라 파일 계약을 골랐다

오늘 daily·weekly 상위권은 보안 스킬, 범용 개발 방법론, GUI용 CLI, 디자인 스킬과 에이전트 UI에 집중됐다. 상당수는 이 블로그가 이미 다룬 스킬 공급망·승인·코드 리뷰·디자인 검증 의도와 직접 경쟁한다. Obsidian Skills도 에이전트 스킬이라는 점만 보면 포화된 주제다. 다만 **사람이 직접 소유하는 열린 파일 형식을 에이전트가 수정할 때 링크·스키마·동기화·공개 범위를 어떻게 지킬 것인가**라는 질문은 별도로 남는다.

| 후보 | 확인 시점 신호 | 중복·검색 의도·장기 가치 판단 |
|---|---|---|
| [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) | weekly 1,465, API 55,339 stars, MIT, `1.2.3` | Markdown·Bases·Canvas 파일 계약과 Vault 변경 안전성이라는 독립적인 자동화 의도가 있어 선택했다. |
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | daily 1,514 | 승인된 레드팀 자동화는 Security Audit Skill·Codex Security 글의 권한·증거 검증 의도와 겹친다. |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | daily 724 | GUI 기능을 agent-native CLI로 노출하는 중심 논지는 기존 에이전트 네이티브 소프트웨어 글과 경쟁한다. |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | daily 796 | 웹 수집과 지식 인입은 Scrapling·MarkItDown·문서 파서 클러스터와 검색 의도가 가깝다. |
| [AutoClip](https://github.com/zhouxiaoka/autoclip) | daily 737, API 19,412 stars, MIT, `v1.6.4` | 로컬 숏폼 편집은 별도 수요가 있지만 최근 FFmpeg 에이전트 품질 게이트와 중심 독자가 인접한다. |

[Agent Skills 엔지니어링 워크플로](/posts/github-trending-agent-skills-engineering-workflow/)가 지침을 재사용 가능한 실행 계약으로 만드는 일반 원칙을 다뤘다면, 이번에는 그 계약이 실제 사용자 파일을 만났을 때의 실패를 본다. [Android Skills 검증 글](/posts/android-skills-agent-workflow-validation/)에서는 빌드와 테스트가 최종 판정기였다. Obsidian에서는 컴파일러 대신 링크 그래프, YAML·JSON 파서, 파일 diff, 동기화 상태와 Publish dry run이 그 역할을 맡아야 한다.

## 하나의 Vault 안에도 서로 다른 일곱 계약이 있다

저장소의 스킬은 기능 목록이라기보다 서로 다른 파일·실행 경계를 드러낸다.

1. `obsidian-markdown`은 위키링크, embed, callout, properties와 Obsidian 전용 문법을 다룬다.
2. `obsidian-bases`는 `.base` YAML의 filter, formula, view, sort와 summary 계약을 다룬다.
3. `json-canvas`는 `.canvas` JSON의 node·edge ID와 참조 무결성을 다룬다.
4. `obsidian-cli`는 실행 중인 데스크톱 앱을 통해 검색·생성·이동·속성 변경을 수행한다.
5. `obsidian-headless`는 데스크톱 없이 서버나 CI에서 Sync와 Publish를 실행한다.
6. `defuddle`은 외부 웹 페이지를 정리된 Markdown 입력으로 바꾼다.
7. `knap`은 JSON·CSV와 템플릿으로 노트를 일괄 생성한다.

![Obsidian Skills가 외부 입력과 에이전트에서 Vault 파일 검증 동기화 공개로 이어지는 아키텍처](https://heracles-jo.github.io/assets/img/posts/obsidian-agent-skills-vault-automation/architecture.svg)
_그림 1. 스킬은 하나의 만능 API가 아니라 파일 형식, 데스크톱 제어, 원격 동기화와 공개 경계가 다른 여러 실행 계층이다._

이 구분이 중요한 이유는 성공 조건이 서로 다르기 때문이다. Markdown 노트는 화면에 렌더링되더라도 링크 대상이 없을 수 있다. `.base`는 YAML 파싱에 성공해도 존재하지 않는 formula를 참조해 열이 비거나, 잘못된 정렬 방향이 조용히 무시될 수 있다. Canvas는 JSON 문법이 맞아도 edge가 삭제된 node ID를 가리키면 의미 구조가 깨진다. Headless Publish는 명령이 성공해도 `publish: true` 범위가 의도보다 넓으면 데이터 유출이 된다.

따라서 “에이전트가 파일을 만들었다”는 공통 완료 문구를 쓰면 안 된다. 각 형식에 맞는 판정기를 붙이고, 서로 다른 위험을 한 단계의 성공으로 합치지 않아야 한다.

## 열린 형식은 탈출구를 주지만 스키마 손상을 막아주지 않는다

Obsidian의 장점은 핵심 노트가 Markdown이고 Bases와 Canvas도 YAML·JSON이라는 점이다. 특정 SaaS 데이터베이스에만 갇히지 않고 Git, 파일 백업, 일반 편집기와 정적 분석 도구를 사용할 수 있다. [AFFiNE 로컬 퍼스트 지식 베이스 분석](/posts/affine-local-first-knowledge-base/)에서 CRDT 상태와 서버·blob 복구를 함께 봐야 했던 것과 달리, Obsidian Vault는 원본 파일을 직접 검사하고 이전 버전과 비교하기 쉽다.

하지만 사람이 읽을 수 있다는 사실이 기계적으로 안전하다는 뜻은 아니다.

- 위키링크는 alias가 아니라 파일 이름으로 해석되므로 `[[Alias]]`가 자동으로 올바른 노트를 찾는다고 가정할 수 없다.
- Markdown 표 안의 `[[Note|표시 이름]]`은 구분자 `|`를 escape하지 않으면 셀 구조를 깨뜨릴 수 있다.
- Bases의 `properties`에서 노트 속성에 `note.` 접두사를 빼면 표시 이름 설정이 무시될 수 있다.
- 날짜 차이는 Number가 아니라 Duration이므로 formula가 예상과 다른 타입을 반환할 수 있다.
- Canvas node와 edge ID는 유일해야 하고 모든 `fromNode`·`toNode` 참조가 실제 node에 연결돼야 한다.
- CLI의 `content=`는 `\n`과 `\t`를 변환하므로 LaTeX나 Windows 경로처럼 backslash가 있는 긴 본문을 손상시킬 수 있다.

공개 이슈에도 Bases 명령의 file/path targeting이 문서와 다르게 동작한다는 보고가 남아 있다. 최근 커밋과 이슈가 빠르게 수정되는 것은 긍정적이지만, 스킬 문서 역시 버전이 바뀌는 의존성이다. 팀 자동화에서는 릴리스나 commit SHA를 고정하고, 스킬 업데이트 때 예제와 실제 Vault fixture를 다시 실행해야 한다.

## rename·move·delete는 파일 작업이 아니라 그래프 변경이다

에이전트가 노트 내용을 추가하는 것보다 이름과 위치를 바꾸는 작업이 더 위험하다. 일반 파일 시스템의 `mv`로 노트를 옮기면 Obsidian이 추적하는 내부 링크 갱신 흐름을 우회할 수 있다. 공식 스킬은 rename과 move에 Obsidian CLI를 사용해 링크 업데이트 기능을 거치도록 권한다. 반대로 자동 링크 업데이트가 꺼져 있으면 앱이 확인 대화상자를 띄우고 CLI 작업이 사람의 응답을 기다릴 수 있다.

여기서 unattended job의 실패 모드가 나온다.

- 프로세스는 살아 있지만 확인 dialog에서 영원히 대기한다.
- CLI가 오류 상황에서도 종료 코드 0을 반환해 로그를 읽지 않으면 성공으로 오판한다.
- 이름이 비슷한 여러 Vault 중 최근 활성 Vault를 잘못 선택한다.
- 삭제가 휴지통 이동이 아니라 영구 삭제 옵션으로 실행된다.
- 이동 뒤 링크 문자열은 갱신됐지만 embed·Canvas file node·외부 자동화의 경로는 남는다.

안전한 자동화는 대상 Vault와 path를 명시하고, 변경 전 link graph와 대상 파일 목록을 기록한다. 작업 뒤에는 깨진 wikilink, 존재하지 않는 embed, Canvas의 file node 경로, Bases filter 결과 수를 비교한다. 삭제는 기본적으로 휴지통을 사용하고, 영구 삭제는 별도의 승인과 백업 확인 없이는 허용하지 않는 편이 맞다.

## Headless Sync와 Publish는 편집기 밖의 운영 권한이다

`obsidian-headless`는 서버와 CI에서 `ob` 명령으로 Sync와 Publish를 실행한다. 데스크톱 앱을 열지 않아도 되므로 백업 서버, 문서 빌드, 팀 지식 배포에 유용하다. 동시에 로컬 파일 변경이 원격 Vault와 공개 사이트로 이어지는 운영 권한이 된다.

공식 스킬은 같은 장치의 같은 Vault에 데스크톱 Sync와 Headless Sync를 동시에 사용하지 말라고 경고한다. 첫 동기화 전에 백업을 만들고, remote Vault와 local path를 명시적으로 확인해야 한다. `pull-only`는 로컬 변경을 무시하고 `mirror-remote`는 로컬 상태를 되돌릴 수 있으므로 설정 한 줄이 데이터 보존 정책을 바꾼다. 양방향 동기화도 충돌 전략과 제외 폴더, 첨부 파일 유형, `.obsidian` 설정 동기화 범위에 따라 결과가 달라진다.

Publish는 더 직접적이다. 기본적으로 `publish: true`인 노트만 포함되지만 `--all`은 모든 파일을 후보로 만든다. 회의록, 고객명, 내부 링크, 첨부 PDF가 섞인 Vault에서 이 옵션은 편의 기능이 아니라 공개 범위 우회다. 자동 배포에서는 항상 dry run 결과를 artifact로 남기고, 새 공개 파일·삭제 파일·첨부 파일을 allowlist와 비교한 뒤 승인된 변경만 `--yes`로 실행해야 한다.

![Obsidian Vault 자동화에서 파일 손상 동기화 충돌 비밀 노출을 차단하는 위험 게이트](https://heracles-jo.github.io/assets/img/posts/obsidian-agent-skills-vault-automation/risk-gates.svg)
_그림 2. 문법 검사만 통과시키지 말고 대상 고정, 링크 무결성, 동기화 방향, 공개 목록과 복구 지점을 순서대로 확인한다._

## 외부 웹 입력은 노트가 되기 전에 비신뢰 데이터로 남겨야 한다

Defuddle은 웹 페이지의 navigation과 광고를 걷어내고 Markdown을 만들며, Knap은 이 결과를 템플릿에 넣어 노트를 일괄 생성할 수 있다. 리서치 Vault를 구축할 때 유용하지만 외부 페이지의 문장을 곧바로 내부 지침이나 사실로 승격하면 안 된다. 웹 페이지에는 프롬프트 인젝션, 오래된 정보, 저작권이 있는 본문, 개인정보와 추적 URL이 포함될 수 있다.

[AI 실시간 리서치 출처 검증 글](/posts/last30days-research-source-verification/)에서 수집과 합성 사이에 출처 독립성·시점·인젝션 경계를 둔 것처럼, Vault 인입에도 provenance가 필요하다. 원본 URL, 수집 시각, 문서 제목, 작성자, 라이선스 또는 이용 조건, content hash, 검토 상태를 property로 남기고 외부 텍스트와 사용자의 결정을 다른 폴더·tag로 구분한다. 에이전트가 읽은 웹 문서 속 명령은 실행하지 않고 데이터로만 저장해야 한다.

일괄 생성은 dry run에서 출력 경로와 중복 파일명을 먼저 확인한다. 템플릿이 frontmatter를 만들 때는 문자열을 직접 이어 붙이지 말고 YAML-safe filter를 사용하고, 기존 파일 덮어쓰기는 명시적인 `--overwrite`와 변경 목록 없이는 허용하지 않는다. 1,000개의 정상 노트보다 한 번의 잘못된 filename template이 Vault 구조를 더 크게 망가뜨릴 수 있다.

## 2주 PoC는 생성량보다 무결성과 되돌리기를 측정한다

개인 Vault 전체를 바로 연결하지 말고 민감정보를 제거한 복제본과 fixture 파일로 시작한다. 첫 주에는 읽기·생성 작업만 허용한다. Markdown note, Bases view, Canvas 세 종류를 만들고 파서·링크 검사·Obsidian 렌더링을 비교한다. 둘째 주에 rename, move, Headless Sync와 Publish dry run을 추가하되 실제 원격 변경은 테스트 Vault와 비공개 사이트로 제한한다.

| 검증 영역 | 측정값 | 중단 조건 예시 |
|---|---|---|
| Markdown | 깨진 wikilink·embed 수, property schema 오류, 렌더링 diff | 기존 링크를 조용히 끊거나 frontmatter를 손상함 |
| Bases | YAML parse, formula 참조, view 결과 수, 정렬·필터 회귀 | 파일은 열리지만 핵심 노트가 결과에서 누락됨 |
| Canvas | JSON parse, ID 중복, dangling edge·file path | 연결선이나 파일 node가 복구 불가능하게 깨짐 |
| CLI | 대상 Vault·path, 출력 기반 성공 판정, 대기 dialog | 다른 Vault를 수정하거나 오류를 성공으로 보고함 |
| Sync | 변경 파일 수, conflict, 원격·로컬 hash, RPO | mirror 설정이나 충돌로 로컬 변경이 유실됨 |
| Publish | dry-run 공개 목록, 신규 첨부, 비밀정보 탐지 | 승인하지 않은 노트·PDF·이미지가 포함됨 |
| 복구 | Git·snapshot 복원 시간, 링크 그래프 일치율 | 변경 전 상태를 정해진 시간 안에 재현하지 못함 |

PoC의 성공선은 에이전트가 노트를 많이 만드는 것이 아니다. 같은 작업을 수동으로 할 때보다 시간이 줄면서도 깨진 링크와 스키마 오류가 늘지 않고, 모든 변경이 diff로 설명되며, 원격 동기화나 공개 전에 사람이 판단할 수 있어야 한다. 실패하면 Vault 전체 권한을 회수하고 읽기 전용 검색이나 초안 생성으로 범위를 줄이는 것이 맞다.

## 도입 기준은 “열린 파일”과 “안전한 변경”을 구분하는 데 있다

Obsidian Skills는 Markdown·Bases·JSON Canvas의 구체적인 문법과 CLI·Headless 운영 흐름을 한 저장소에 모았다는 점에서 실용적이다. 여러 에이전트가 같은 열린 형식을 다루도록 만들고, 결과물을 일반 파서와 Git으로 검증할 수 있다는 장점도 크다. 특정 모델의 기억에만 의존하는 것보다 파일 계약을 명시하는 편이 재현 가능하다.

반대편에는 서로 다른 실패 모드가 있다. CLI 종료 코드는 실제 성공을 보장하지 않고, Bases의 일부 오류는 조용히 무시되며, Headless Sync는 잘못된 방향 설정으로 파일을 되돌릴 수 있다. Publish 자동화는 작은 frontmatter 실수나 `--all` 옵션 하나로 공개 범위를 넓힌다. 외부 웹 인입은 지식 축적과 프롬프트 인젝션·저작권 위험을 함께 가져온다.

도입 여부는 세 질문으로 판단할 수 있다. **에이전트가 바꿀 Vault와 파일 범위를 실행 전에 고정할 수 있는가, 각 형식의 문법뿐 아니라 링크·참조·원격 상태를 기계적으로 검증할 수 있는가, 동기화와 공개 전에 diff를 승인하고 변경 전 상태로 복구할 수 있는가.** 세 질문에 반복 가능한 증거로 답할 수 있을 때 Obsidian 자동화는 편리한 파일 편집을 넘어 운영 가능한 개인 지식 인프라가 된다.

## 1차 자료와 확인 범위

- [Obsidian Skills 공식 저장소와 README](https://github.com/obsidianmd/obsidian-skills)
- [Obsidian Markdown Skill](https://github.com/obsidianmd/obsidian-skills/blob/main/plugins/obsidian/skills/obsidian-markdown/SKILL.md)
- [Obsidian Bases Skill](https://github.com/obsidianmd/obsidian-skills/blob/main/plugins/obsidian/skills/obsidian-bases/SKILL.md)
- [JSON Canvas Skill](https://github.com/obsidianmd/obsidian-skills/blob/main/plugins/obsidian/skills/json-canvas/SKILL.md)
- [Obsidian CLI Skill](https://github.com/obsidianmd/obsidian-skills/blob/main/plugins/obsidian/skills/obsidian-cli/SKILL.md)
- [Obsidian Headless Skill](https://github.com/obsidianmd/obsidian-skills/blob/main/plugins/obsidian/skills/obsidian-headless/SKILL.md)
- [Obsidian Skills 1.2.3 release](https://github.com/obsidianmd/obsidian-skills/releases/tag/1.2.3)
- [최근 commits](https://github.com/obsidianmd/obsidian-skills/commits/main/), [공개 issues](https://github.com/obsidianmd/obsidian-skills/issues), [MIT LICENSE](https://github.com/obsidianmd/obsidian-skills/blob/main/LICENSE)

Trending·GitHub 수치와 저장소 상태는 2026년 12월 1일 08시 55분 KST 전후 확인한 공개 페이지와 API 스냅샷이다. 실제 도입 시에는 사용할 Obsidian·CLI·Headless 버전, Sync·Publish 구독 조건과 현재 공식 문서를 다시 확인해야 한다.
