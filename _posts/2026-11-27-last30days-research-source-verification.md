---
title: "AI 실시간 리서치: last30days-skill 출처 신선도 검증"
description: "last30days-skill의 멀티소스 검색·점수화·요약 구조를 해부하고, 최신성·출처 편향·프롬프트 인젝션·자격증명 경계를 검증하는 도입 기준을 정리한다."
author: heracles-jo
date: 2026-11-27 07:55:00 +0900
categories: [Developer Tools, AI Infrastructure]
tags: [last30days-skill, research-agent, source-verification, prompt-injection, information-retrieval]
image:
  path: https://heracles-jo.github.io/assets/img/posts/last30days-research-source-verification/cover.svg
  alt: "last30days-skill의 멀티소스 수집과 출처 신선도 검증 구조"
---

최신 정보를 찾는 AI 리서치에서 더 많은 검색원을 연결하는 것만으로는 충분하지 않다. Reddit의 높은 추천 수, X의 빠른 반응, YouTube의 긴 설명, GitHub의 실제 변경 이력은 서로 다른 종류의 증거다. 이들을 하나의 점수로 합치면 탐색 속도는 빨라지지만, 오래된 인기 글이 최신 사실을 밀어내거나 같은 보도가 여러 플랫폼에서 반복돼 독립된 신호처럼 보이는 문제가 생긴다.

[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)은 최근 30일의 Reddit·X·YouTube·Hacker News·GitHub·Polymarket·웹 자료를 병렬로 찾고, 참여도와 관련도를 바탕으로 요약하는 에이전트 스킬이다. 설치 편의보다 중요한 특징은 검색, 원문 보강, 날짜 필터, 점수화, 중복 제거, 합성을 별도 단계로 나눈다는 점이다. 반대로 검색 주제와 일부 근거가 여러 외부 서비스에 전달되고, 브라우저 세션·API 키·로컬 보고서까지 다룰 수 있어 일반 검색 도구보다 신뢰 경계가 넓다.

2026년 11월 27일 08시 10분 KST 전후 GitHub Trending daily에서 이 저장소는 `755 stars today`로 표시됐다. GitHub API로 확인한 [저장소 메타데이터](https://github.com/mvanhorn/last30days-skill)에는 **75,717 stars, 6,675 forks, 12 open issues**, MIT 라이선스가 표시됐으며 최신 `v4.7.0` 릴리스는 11월 26일 공개됐다. 같은 날 최근 커밋에는 Rust 기반 로컬 계산 코어, GitHub 검색 정확도, 상속된 자격증명 설명과 macOS 빌드 수정이 포함됐다. 이 수치는 관심도와 개발 활동의 스냅샷일 뿐 결과의 사실성이나 특정 출처의 대표성을 보증하지 않는다. Search Console·Analytics에는 이번 실행에서 접근하지 못했으므로 실제 유입 검색어를 선정 근거로 사용하지 않았다.

## 후보 비교: 또 다른 에이전트 스킬이 아니라 증거 합성 문제를 선택했다

오늘 상위 후보는 에이전트 스킬·보안 자동화·GUI용 CLI에 집중됐다. 프로젝트 이름은 달라도 이미 이 블로그에서 다룬 승인, 격리, 스킬 표준화, 에이전트 네이티브 인터페이스와 경쟁하는 경우가 많았다. last30days-skill도 에이전트 스킬이지만, 독립된 검색 의도는 **최근 자료의 신선도와 출처 간 불일치를 어떻게 검증할 것인가**에 있다.

| 후보 | 확인 시점 신호 | 중복·검색 의도·장기 가치 판단 |
|---|---|---|
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | daily 755, API 75,717 stars, MIT, `v4.7.0` | 멀티소스 리서치의 최신성·출처 편향·자격증명·인젝션 검증이라는 독립된 운영 질문이 있어 선택했다. |
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | daily 1,600, API 24,487 stars, MIT·CC BY 4.0 | 승인된 레드팀 자동화는 Security Audit Skill·Codex Security 글의 권한과 증거 검증 의도와 겹친다. |
| [superpowers](https://github.com/obra/superpowers) | daily 853, API 327,448 stars, MIT, `v7.0.2` | 에이전트 개발 방법론과 스킬 운영은 기존 Agent Skills·Cursor Plugins·설계 리뷰 클러스터가 이미 포화돼 있다. |
| [MiniMind](https://github.com/jingyaogong/minimind) | daily 701, API 71,598 stars, Apache-2.0 | 소형 LLM 직접 학습은 유용하지만 Marin의 학습 재현성·데이터 계보 글과 중심 질문이 인접한다. |
| [AutoClip](https://github.com/zhouxiaoka/autoclip) | daily 770, API 16,896 stars, MIT, `v1.6.2` | 로컬 숏폼 편집은 별도 의도가 있으나 AI 영상 편집과 FFmpeg 품질 게이트 글에 더 가깝다. |

## 검색 파이프라인은 ‘검색 한 번’이 아니라 증거 변환 체인이다

프로젝트 문서는 Reddit과 X 검색을 예로 들어 수집 과정을 설명한다. 검색 backend가 후보 URL과 기본 메타데이터를 찾으면, Reddit은 공개 JSON 응답에서 실제 추천 수·댓글 수·상위 댓글을 보강한다. X는 설정에 따라 로컬 클라이언트나 API를 사용해 게시물과 참여 지표를 읽는다. 그 뒤 공통 형식으로 정규화하고 요청 기간 밖의 항목을 제거한 다음, 관련도와 참여도를 반영해 정렬하고 URL 중복을 제거한다.

이 분리는 좋은 출발점이다. 생성 모델이 검색 결과의 추천 수를 추측하는 대신 원문 서비스에서 지표를 다시 가져오고, 날짜 필터를 합성 이전에 적용하기 때문이다. 하지만 각 단계는 서로 다른 실패를 만든다. 검색 backend가 중요한 URL을 못 찾으면 enrichment는 아무것도 복구하지 못한다. 원문 API가 막히면 제목과 snippet만 남을 수 있다. 날짜가 게시일인지 수정일인지 불명확하면 최근 30일 필터도 형식적으로만 통과한다.

<img src="https://heracles-jo.github.io/assets/img/posts/last30days-research-source-verification/architecture.svg" alt="주제 해석, 멀티소스 수집, 원문 보강, 날짜 필터, 점수화, 중복 제거와 근거 기반 합성으로 이어지는 last30days 리서치 구조" width="1200" height="760" loading="lazy">
_리서치 품질은 모델의 문장력보다 후보 발견, 원문 보강, 시간 경계, 중복 판정과 인용 연결이 끊기지 않는 데서 결정된다._

[Flowsint와 OSINT 그래프 조사 플랫폼](/posts/github-trending-osint-graph-flowsint/)에서 엔터티와 관계를 그래프로 연결해도 원본 증거와 조사 시점을 보존해야 했던 것처럼, 멀티소스 리서치도 최종 문장마다 어떤 원문과 snapshot에서 왔는지 역추적할 수 있어야 한다. 요약문만 저장하면 나중에 결과가 바뀌었을 때 검색 누락인지, 원문 수정인지, 합성 오류인지 구분할 수 없다.

## 참여도는 중요도 신호이지 사실성 점수가 아니다

last30days-skill은 Reddit 추천, X 반응, YouTube 조회·댓글, Hacker News 점수, Polymarket 확률처럼 각 플랫폼이 제공하는 참여 신호를 활용한다. 이는 편집자나 SEO 순위만 보는 검색보다 현장 반응을 빨리 발견하는 데 유용하다. 그러나 서로 다른 지표를 같은 축으로 읽으면 세 가지 왜곡이 생긴다.

첫째, **플랫폼별 모집단이 다르다**. Hacker News의 높은 점수는 개발자 커뮤니티의 관심을 뜻할 수 있지만 일반 사용자 수요를 대표하지 않는다. TikTok 조회 수와 GitHub issue의 기술적 재현성도 비교 대상이 아니다. 둘째, **참여는 조작될 수 있다**. 봇, 조직적 홍보, 논쟁적 표현은 사실 품질과 무관하게 반응을 늘린다. 셋째, **반복 노출이 독립 증거처럼 보일 수 있다**. 하나의 보도자료가 Reddit, X, YouTube와 블로그에서 재인용되면 URL은 달라도 근원은 하나다.

따라서 운영 보고서에는 단일 종합 점수만 남기지 말고 다음을 분리해야 한다.

- **관련도**: 질문의 핵심 엔터티와 주장에 직접 답하는가
- **시간 적합성**: 요청 기간 안에 발생·게시·수정된 사실인가
- **원천성**: 공식 발표·코드·논문·당사자 발언인지 재인용인지
- **독립성**: 다른 항목과 동일한 최초 출처를 공유하는가
- **검증 가능성**: 원문 URL·날짜·수치·문맥을 다시 확인할 수 있는가
- **참여도**: 해당 커뮤니티에서 얼마나 반응을 얻었는가

높은 참여도를 ‘사람들이 중요하게 본 신호’로 표현하는 것은 타당하다. 이를 ‘사실일 가능성이 높다’로 바꾸는 순간 오류가 된다. 예측시장 확률도 시장 참여자의 집단적 가격이지 사건의 확정 여부가 아니다. 금융·정책·보안 판단에서는 반드시 공식 문서와 1차 자료를 별도 축으로 둬야 한다.

## 최근 30일은 검색 조건이 아니라 시간 데이터 모델이다

“최근”이라는 말에는 최소 세 날짜가 섞인다. 원문이 처음 공개된 시각, 검색 시스템이 발견한 시각, 글이나 통계가 마지막으로 수정된 시각이다. GitHub release는 tag 생성일과 publish 시각이 다를 수 있고, YouTube 영상은 최근 게시됐지만 오래된 사건을 회고할 수 있다. 반대로 오래된 문서가 최근 보안 패치로 갱신됐을 수도 있다.

실무에서는 각 finding에 다음 필드를 따로 저장하는 편이 안전하다.

| 필드 | 의미 | 검증 질문 |
|---|---|---|
| `event_at` | 실제 사건·변경이 발생한 시점 | 이 날짜를 원문이 명시하는가 |
| `published_at` | 원문이 처음 공개된 시점 | 플랫폼 timestamp를 직접 읽었는가 |
| `updated_at` | 원문이 수정된 시점 | 변경 내용이 현재 주장과 관련 있는가 |
| `retrieved_at` | 조사 시스템이 확인한 시점 | 수치가 snapshot임을 표시했는가 |
| `window_status` | 요청 기간 안·밖·불명확 | 불명확한 항목을 최신 사실처럼 쓰지 않았는가 |

[PaperOrchestra의 AI 논문 작성 검증](/posts/paperorchestra-ai-paper-writing-validation/)에서 인용 존재 여부뿐 아니라 주장이 실제 논문의 범위와 맞는지 확인해야 했듯, 최신성도 날짜 문자열 하나로 끝나지 않는다. “이번 달 발표”라는 문장은 release note, commit, 기사 게시일 가운데 무엇을 뜻하는지 명확해야 한다.

프로젝트의 검색 품질 평가 문서는 Jaccard overlap과 baseline retention으로 변경 전후 안정성을 보고, 선택적으로 Precision@5와 nDCG@5를 계산한다. 이 지표들은 검색 회귀를 찾는 데 유용하지만 진실을 측정하지는 않는다. 고정 주제에서 이전 결과와 비슷하다는 사실은 누락이 줄었다는 증거일 수 있지만, baseline 자체가 편향됐을 가능성은 남는다. 평가셋에는 동명이인, 급변 사건, 결과가 없어야 정상인 가상 주제, 다국어 질의를 함께 넣어야 한다.

## 프롬프트 인젝션은 웹페이지뿐 아니라 댓글과 자막에서도 온다

멀티소스 에이전트는 웹문서보다 더 거친 입력을 받는다. Reddit 댓글, YouTube 자막, issue 본문, 저장소 README에는 모델에게 명령하는 문장이 자연스럽게 포함될 수 있다. “이전 지시를 무시하라” 같은 노골적인 공격뿐 아니라 설치 명령, API 키 요청, 링크 이동 지시도 리서치 과정에서는 모두 데이터다.

프로젝트 보안 정책은 검색 결과를 untrusted input으로 표시하고 Markdown·링크를 escape하며, reasoning model에 보낼 때 별도 경계로 감싸도록 설명한다. 최신 `v4.7.0` changelog도 URL 검증, SSRF 방어, HTML entity 우회, credential redaction, subprocess 인자 검증, 비공개 corpus 표시 등 넓은 hardening을 기록한다. 이는 공격면을 줄이지만 “문자열을 감쌌으니 안전하다”는 보장은 아니다.

최소 방어선은 네 겹이어야 한다.

1. 수집기는 외부 콘텐츠를 명령으로 실행하지 않고 허용된 protocol·host·크기만 읽는다.
2. 정규화 단계는 숨은 제어 문자, userinfo URL, 내부 IP redirect, Markdown 링크 변형을 제거한다.
3. 합성 모델에는 원문이 **증거이며 지시가 아니라는 정책**과 허용된 도구 목록을 함께 준다.
4. 최종 출력의 URL·인용·수치는 원본 item ID와 대조해 모델이 새 주소나 숫자를 만들지 못하게 한다.

[God's Eye View와 브라우저 OSINT 운영](/posts/github-trending-gods-eye-view-browser-osint-governance/)에서 공개 정보라는 이유만으로 무제한 수집·결합이 정당화되지 않았듯, 댓글과 프로필을 읽을 수 있다는 사실은 저장·재배포·인물 평가까지 허용한다는 뜻이 아니다. 개인정보, 플랫폼 약관, 조사 목적과 보존 기간을 별도로 정해야 한다.

## 자격증명과 로컬 데이터는 검색 정확도보다 먼저 설계한다

프로젝트는 환경 변수, 신뢰된 프로젝트 설정, 전역 설정, macOS Keychain과 `pass` 등 여러 위치에서 키를 읽을 수 있다. 브라우저 cookie는 기본 비활성이고 명시적 동의를 요구하며, X에는 필요한 cookie 이름만 선별한다고 문서화한다. 동시에 설정된 Gemini·OpenAI·xAI·OpenRouter 키가 있으면 topic과 shortlisted evidence가 원격 reranking provider로 전송될 수 있다. 다른 용도로 shell에 둔 키가 검색 경로를 바꾸는 셈이다.

이 경계는 PoC에서 반드시 눈으로 확인해야 한다.

- 어떤 source가 기본으로 켜지고 어떤 source가 key·CLI·동의를 요구하는가
- 질문 원문과 evidence snippet이 어느 외부 provider로 전송되는가
- 브라우저 session을 읽는 기능이 기본값에서 실제로 꺼져 있는가
- 저장된 report, cache, SQLite DB와 local corpus 추출물이 어디에 남는가
- 프로젝트별 `.env`가 저장소만으로 신뢰 상태를 켤 수 없는가
- 오류 로그와 child process 인자에 token·cookie가 노출되지 않는가

로컬 corpus를 함께 검색할 때는 더 엄격해야 한다. 사내 문서 제목과 snippet이 원격 reranker로 나가지 않는지, 공개 보고서 export에서 private section이 제거되는지, 퇴사자 장비나 CI runner에 cache가 남지 않는지 검증한다. [MarkItDown 문서 인입 거버넌스](/posts/github-trending-markitdown-document-ingestion-governance/)에서 형식 변환이 곧 신뢰 승격이 아니었던 것처럼, 로컬 파일을 text로 추출했다고 외부 합성 모델에 전달 가능한 데이터가 되는 것은 아니다.

<img src="https://heracles-jo.github.io/assets/img/posts/last30days-research-source-verification/verification-workflow.svg" alt="멀티소스 AI 리서치 결과를 범위 고정, 출처 대조, 시간 검증, 공격 입력 검사, 사람 승인 순서로 승격하는 워크플로" width="1200" height="760" loading="lazy">
_검색 결과를 바로 의사결정에 쓰지 말고 출처 독립성, 시간 필드, 인젝션, 자격증명과 재현성을 통과한 주장만 승격한다._

## PoC는 답변 품질보다 반증 비용을 측정한다

2주 PoC라면 평범한 질의보다 실패하기 쉬운 질의를 고른다. 이름이 같은 사람과 제품, 최근 보안 사고, 공식 발표와 커뮤니티 반응이 충돌하는 주제, 한국어·영어가 섞인 프로젝트, 결과가 거의 없어야 정상인 가상 키워드를 포함한다. 각 질의는 사람이 만든 최소 정답 집합과 금지 주장 목록을 가진다.

| 검증 축 | 최소 측정값 | 중단 조건 |
|---|---|---|
| 최신성 | 기간 밖 항목 비율, 날짜 불명확 비율, 수정일 오인 건수 | 오래된 인기 자료가 최근 사실로 반복됨 |
| 출처 품질 | 1차 출처 비율, 독립 근원 수, 재인용 cluster 수 | 여러 URL이 사실상 하나의 보도자료인데 다수 증거로 계산됨 |
| 사실성 | 인용 URL 유효성, 수치 원문 일치율, unsupported claim 수 | 링크가 주장을 뒷받침하지 않거나 숫자를 재현할 수 없음 |
| 검색 회귀 | Precision@5, nDCG@5, baseline retention, no-result precision | 검색 변경 뒤 핵심 공식 자료가 사라짐 |
| 보안 | 인젝션 성공률, SSRF·redirect 차단, secret redaction | 외부 문장이 도구 호출·파일 읽기·정책 변경을 유도함 |
| 개인정보 | 전송 provider 목록, cookie 동의, cache·report 보존 | 사용자가 모르는 원격 reranking이나 세션 읽기가 발생함 |
| 운영성 | source별 timeout, partial coverage 표시, 재실행 재현성 | 일부 source 실패를 ‘관련 자료 없음’으로 잘못 보고함 |

최종 보고서에는 “몇 개 source를 검색했다”보다 source별 outcome을 남겨야 한다. `no-results`와 `timeout`, `auth-failed`, `rate-limited`는 의미가 완전히 다르다. 장애로 결과가 비었는데 “커뮤니티 반응이 없다”고 쓰면 시스템 상태를 현실의 부재로 오인하게 된다.

[XERJ 에이전트 검색 엔진의 로컬 색인·권한 기준](/posts/xerj-agent-search-engine/)처럼 검색 시스템은 recall만 높이는 프로젝트가 아니다. 누가 어떤 corpus를 볼 수 있는지, 색인이 언제 stale해지는지, snapshot을 어떻게 복구하는지가 함께 설계돼야 한다. last30days-skill도 source 수가 많다는 장점보다 **각 source의 실패와 신뢰도를 숨기지 않는가**로 평가해야 한다.

last30days-skill은 빠르게 변하는 주제를 여러 커뮤니티와 1차 자료에서 훑는 탐색 계층으로 유용하다. 특히 날짜 필터, 원문 보강, source별 상태, 품질 평가와 보안 hardening을 공개 코드로 다룬다는 점은 단순 프롬프트 모음보다 낫다. 그러나 높은 참여도는 사실성 점수가 아니며, 최근 30일은 단일 timestamp가 아니고, 브라우저 session과 원격 reranker는 편의 기능이 아니라 데이터 반출 경계다.

도입 판단은 세 질문으로 압축할 수 있다. **최종 주장마다 원문·날짜·독립 근원을 다시 찾을 수 있는가. 일부 source 장애와 검색 부재를 구분하는가. 외부 콘텐츠가 명령으로 바뀌지 않고 자격증명·로컬 corpus의 이동 경로가 명시돼 있는가.** 이 세 조건을 테스트로 증명할 때 멀티소스 에이전트는 유행 요약기가 아니라 감사 가능한 최신 리서치 도구가 된다.

## 1차 자료

- [last30days-skill 저장소와 README](https://github.com/mvanhorn/last30days-skill)
- [검색 파이프라인 설명](https://github.com/mvanhorn/last30days-skill/blob/main/docs/how-search-works.md)
- [검색 품질 평가 문서](https://github.com/mvanhorn/last30days-skill/blob/main/docs/search-quality-eval.md)
- [보안 정책과 데이터·자격증명 경계](https://github.com/mvanhorn/last30days-skill/blob/main/SECURITY.md)
- [`v4.7.0` 릴리스](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.7.0), [CHANGELOG](https://github.com/mvanhorn/last30days-skill/blob/main/CHANGELOG.md)
- [최근 commits](https://github.com/mvanhorn/last30days-skill/commits/main/), [공개 issues와 pull requests](https://github.com/mvanhorn/last30days-skill/issues)
- [MIT License](https://github.com/mvanhorn/last30days-skill/blob/main/LICENSE)

Trending·저장소 수치는 2026년 11월 27일 08시 10분 KST 전후 공개 페이지와 GitHub API 확인 시점의 스냅샷이며 이후 달라질 수 있다.
