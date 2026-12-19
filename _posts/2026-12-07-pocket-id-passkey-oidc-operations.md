---
title: "Pocket ID 패스키 OIDC: 홈랩·중소 조직 인증을 비밀번호 없이 운영하는 기준"
description: "Pocket ID의 패스키 전용 OIDC를 홈랩과 중소 조직에 도입할 때 복구 자격 증명, WebAuthn origin, client·session 폐기, 백업과 관리자 잠금 방지를 검증한다."
author: heracles-jo
date: 2026-12-07 08:30:00 +0900
categories: [Security, Self Hosting]
tags: [pocket-id, passkeys, openid-connect, identity-provider, self-hosting]
image:
  path: https://heracles-jo.github.io/assets/img/posts/pocket-id-passkey-oidc-operations/cover.svg
  alt: "Pocket ID가 패스키 인증과 OIDC client를 연결하고 복구와 세션 폐기를 통제하는 구조"
---

홈랩 서비스가 늘면 애플리케이션마다 비밀번호와 2단계 인증을 관리하는 비용이 커진다. 작은 조직도 전용 IAM 팀 없이 Grafana, Git, 문서, VPN과 관리 도구의 계정을 함께 운영해야 한다. OIDC provider를 두면 로그인 경로를 모을 수 있지만, Keycloak급 기능과 운영 복잡도가 항상 필요한 것은 아니다.

[pocket-id/pocket-id](https://github.com/pocket-id/pocket-id)는 passkey 인증만 지원하는 OpenID Connect Certified provider다. 공식 문서는 Docker Compose를 권장 설치 경로로 두고 binary, Helm과 Podman도 제공한다. 간단한 화면과 passwordless 경험은 강점이지만, 비밀번호가 없다는 사실이 복구 책임까지 없애지는 않는다. **패스키를 잃은 관리자, 잘못된 origin, 남아 있는 애플리케이션 session과 복구 불가능한 backup이 실제 운영 위험**이다.

2026년 12월 19일 KST에 공식 저장소·문서·릴리스를 다시 확인했으며 최신 안정 릴리스는 `v3.2.0`이었다. 아래 평가는 12월 7일의 정확한 인기 순위를 주장하지 않는다. 검증 시점에 공개된 설치, account recovery, backup, OIDC와 API 문서를 기준으로 한다.

## 첫 관리자 생성 전부터 takeover 경계를 닫는다

새 Pocket ID instance에는 사용자와 기본 비밀번호가 없다. 공식 first-admin 문서에 따르면 주소에 처음 접근한 사람이 관리자 계정을 만든다. 인터넷에 먼저 공개하고 나중에 설정하면 제3자가 instance를 선점할 수 있다. 따라서 reverse proxy와 HTTPS를 준비하고, 방화벽이나 VPN으로 접근을 제한한 상태에서 첫 관리자를 생성해야 한다.

WebAuthn credential은 relying party ID와 origin에 묶인다. 임시 `http://IP:1411`에서 패스키를 만들고 나중에 `https://id.example.com`으로 바꾸는 방식은 운영 이전이 아니다. 설치 문서도 실제 HTTPS 주소를 처음부터 사용하라고 안내한다. `APP_URL`은 사용자가 접속할 최종 origin으로 고정하고 proxy의 forwarded header, TLS 종료와 시간 동기화를 함께 확인한다.

![Pocket ID의 HTTPS origin, 패스키, OIDC client와 애플리케이션 session 경계](https://heracles-jo.github.io/assets/img/posts/pocket-id-passkey-oidc-operations/trust-boundary.svg)

[Logto identity 인프라 글](/posts/github-trending-logto-identity-infrastructure/)에서 issuer와 redirect URI가 인증 시스템의 실제 경계였듯, Pocket ID도 보기 좋은 로그인 화면보다 `issuer`, callback URL과 browser origin의 일치가 먼저다. wildcard callback은 꼭 필요한 client에만 제한하고, 일반 client에는 정확한 URL을 등록한다.

## 복구 자격 증명은 패스키보다 더 강하게 보호한다

패스키 전용 시스템의 핵심 질문은 “패스키가 안전한가”가 아니라 “모든 패스키를 잃었을 때 누가 어떤 권한으로 복구하는가”다. Pocket ID는 관리자가 사용자의 login code를 만들 수 있고, 유일한 관리자까지 잠긴 경우 실행 환경에서 CLI로 one-time access token을 발급할 수 있다.

```bash
docker compose exec pocket-id /app/pocket-id one-time-access-token <username>
```

공식 문서 기준 이 링크는 한 번 사용하며 1시간 유효하다. 즉 host shell, container 실행 권한 또는 Kubernetes exec 권한은 사실상 최고 등급의 identity recovery credential이다. compose 파일 접근을 일반 운영자에게 넓게 주거나 CI runner가 production socket을 제어하면 패스키를 우회할 수 있다.

운영 기준은 다음처럼 잡는다.

- 관리자마다 동기화 경로가 다른 패스키를 두 개 이상 등록한다.
- 한 개는 일상 기기, 다른 하나는 별도 hardware key나 분리된 password manager에 둔다.
- CLI recovery는 bastion·console 등 제한된 경로에서만 실행하고 audit log를 남긴다.
- one-time link를 chat이나 장기 보존 ticket에 붙이지 않는다.
- 최소 두 명의 관리자와 정기적인 lockout drill을 둔다.

[Vaultwarden 셀프호스트 비밀번호 관리 글](/posts/vaultwarden-self-hosted-password-manager/)에서 vault backup만큼 master credential과 복구 절차가 중요했듯, passkey IdP도 관리자 device 상실과 서버 접근 권한을 하나의 threat model로 봐야 한다.

## client 등록은 redirect URL보다 수명주기 전체를 본다

OIDC client는 이름, callback URL과 secret을 넣으면 연결되지만 production에서는 더 많은 상태가 생긴다. public client는 PKCE를 사용하고, confidential client secret은 주기적으로 회전한다. 사용하지 않는 device code flow는 끄고, 관리 화면과 문서에 owner·환경·redirect URI·logout URL·token lifetime을 기록한다.

Pocket ID 공식 client 문서는 RP-initiated logout과 back-channel logout을 지원한다. 사용자가 Pocket ID에서 로그아웃하거나 session이 폐기되고, client 접근권한을 잃거나 client가 비활성화될 때 back-channel logout URL이 있으면 애플리케이션에 로그아웃을 알린다. 그러나 client가 이를 구현하지 않으면 자체 session은 계속 살아 있을 수 있다.

따라서 탈퇴·기기 분실·권한 제거 시험은 IdP 화면만 보지 않는다.

1. Pocket ID session을 revoke한다.
2. refresh token 재사용이 거부되는지 확인한다.
3. back-channel logout을 받은 client가 local cookie를 폐기하는지 확인한다.
4. 이미 발급된 access token이 resource server에서 언제까지 받아들여지는지 측정한다.

공식 OIDC 문서는 token revocation endpoint가 없고, 서명된 JWT만 검증하는 API는 `exp`까지 revoked token을 받아들일 수 있다고 설명한다. 즉 짧은 access-token lifetime, introspection 또는 userinfo 확인, 애플리케이션 session 폐기를 위험도에 맞게 조합해야 한다. IdP에서 “세션 삭제”를 눌렀다는 사실만으로 모든 서비스가 즉시 로그아웃된 것은 아니다.

### 퇴사와 기기 분실을 시간 제한이 있는 사고로 훈련한다

계정 폐기 절차는 문서 검토가 아니라 stopwatch를 켠 drill로 검증한다. 관리자가 사용자와 group 접근을 제거한 시점부터 VPN, Git, Grafana와 관리자 console의 기존 session이 끝나는 시점까지 잰다. 고위험 관리 서비스는 5분, 일반 내부 서비스는 30분처럼 위험도별 목표를 두고, JWT `exp` 때문에 즉시 끊을 수 없는 client는 예외 목록과 보완 통제를 남긴다. client가 back-channel logout을 받았지만 local session을 지우지 않거나, group claim을 로그인 때만 읽어 권한이 남으면 해당 서비스는 중앙 폐기 지원으로 분류하면 안 된다.

분실 device drill에서는 그 device의 passkey와 관련 session을 폐기한 뒤 다른 등록 device로 정상 로그인하고, 분실 credential의 재인증이 거부되는지 확인한다. 공격자가 이미 browser session을 가진 상황도 별도로 재현한다. 합격 기준은 주요 client 100%에서 신규 token 발급 거부, 관리 서비스 session의 정책 시간 내 종료, audit log에 수행자·대상·client·시각이 연결되는 것이다. 실패한 client가 하나라도 있으면 “SSO 적용 완료” 대신 독립 session 위험이 남은 예외로 운영한다.

이 훈련은 help desk의 본인 확인 경계도 드러낸다. 전화나 chat 요청만으로 login code를 발급하지 않고, 사전에 정한 별도 신원 확인과 두 번째 관리자 승인을 요구한다. login code 발급자와 audit log 삭제 권한을 분리하고, 대량 계정 비활성화나 관리자 group 변경에는 알림을 건다. 패스키 phishing 저항성이 강해도 관리자가 공격자의 복구 요청을 승인하면 같은 결과가 난다.

## API 자동화는 STATIC_API_KEY를 기본값으로 삼지 않는다

Pocket ID의 REST API는 사용자·client 등 자체 구성을 자동화할 수 있다. 공식 문서는 개인 API key, client credentials의 짧은 OAuth token, 환경 변수의 `STATIC_API_KEY` 세 종류를 구분한다. `STATIC_API_KEY`는 모든 관리자 권한을 가지므로 초기 bootstrap 외 상시 automation에 쓰기에는 과하다.

가능하면 작업별 permission을 가진 API key나 confidential client를 만들고, source control에는 secret 자체가 아니라 secret manager reference를 둔다. proxy에서 `/api/admin/` 접근을 LAN·VPN으로 제한할 때도 가장 바깥 proxy에서 enforcement해야 한다. 내부 proxy가 모든 요청을 local IP로 보이게 만들면 규칙이 우회될 수 있다.

[Home Assistant MCP 보안 글](/posts/home-assistant-mcp-security/)에서 인증된 도구 연결과 허용된 관리 작업을 분리했듯, Pocket ID API도 credential이 유효하다는 사실과 사용자 삭제·client secret 회전이 승인됐다는 사실을 분리해야 한다. Terraform이나 script의 계획·적용·감사 주체를 나누고, 삭제 작업에는 별도 승인을 둔다.

automation acceptance test에는 읽기 전용 inventory, 사용자 생성, group 부여, secret 회전과 삭제 거부를 각각 넣는다. 제한된 credential로 허용되지 않은 관리자 endpoint를 호출했을 때 모두 `403`으로 끝나고 상태 변화가 없어야 하며, 회전한 secret은 정해진 전환 시간 뒤 이전 값으로 token을 받을 수 없어야 한다. API key는 owner, 목적, 마지막 사용, 만료일을 inventory에 남기고 90일 이상 사용되지 않은 key를 자동 후보로 올린다. bootstrap용 `STATIC_API_KEY`는 초기 구성 후 제거됐음을 배포 검증에서 확인한다.

## backup은 database와 encryption key를 함께 복원해야 한다

Pocket ID 문서는 backup을 데이터와 `ENCRYPTION_KEY` 두 부분으로 정의한다. SQLite 기본 구성이라면 `pocket-id.db`만 복사해서는 부족하다. `francis.db`에는 관리 설정, sign-in session과 login code가 있고 uploads도 함께 보존해야 한다. PostgreSQL은 database와 선택한 file backend의 upload를 함께 백업한다.

export ZIP에는 users, groups, passkeys, clients, API key, audit log와 signing key가 포함되지만 ZIP 자체는 암호화되지 않는다. 또한 `ENCRYPTION_KEY`는 별도 보관해야 한다. 따라서 backup 저장소 접근은 production DB와 같은 등급으로 보호하고, key와 backup을 한 위치에 무제한 보관하지 않는다.

![Pocket ID 관리자 잠금과 데이터 손실을 막기 위한 복구·백업·세션 폐기 훈련](https://heracles-jo.github.io/assets/img/posts/pocket-id-passkey-oidc-operations/recovery-drill.svg)

[OpenBao 전환 글](/posts/openbao-secrets-management-migration/)에서 snapshot 존재보다 unseal과 client 재연결을 검증했듯, Pocket ID도 격리된 새 instance에 복원한 뒤 다음을 확인해야 한다.

| 복구 시험 | 합격 증거 |
|---|---|
| 관리자 잠금 | CLI token으로 로그인한 뒤 새 passkey 등록, 기존 token 재사용 거부 |
| 전체 복원 | user·passkey·client·upload·설정이 일치하고 signing key 해독 성공 |
| key 상실 | 복구 불가능함을 문서화하고 별도 key escrow 확인 |
| client 폐기 | disabled client의 신규 로그인·token 요청 거부와 back-channel logout |
| 사용자 비활성화 | 주요 앱의 local session이 정책 시간 안에 종료 |

Pocket ID가 잘 맞는 조건은 사용자와 client 수가 제한적이고, passkey를 표준으로 받아들일 수 있으며, host·backup·reverse proxy를 운영할 사람이 있는 홈랩과 중소 조직이다. 복잡한 federation, 세밀한 enterprise policy, 다단계 workflow와 전담 support가 필요하면 더 큰 IAM 제품과 비교해야 한다.

작은 조직에서도 도입 여부는 client 수보다 실패 반경으로 판단한다. 관리 plane, 원격 접속과 source repository를 한 IdP에 동시에 묶기 전에 먼저 저위험 서비스 두세 개를 연결하고 한 달 동안 login 성공률, recovery 요청, session 폐기 시간과 backup 복원 시간을 측정한다. 월간 인증 성공률 99.9%, 관리자 lockout 복구 30분 이내, 격리 환경 복원 2시간 이내 같은 목표를 충족하고 당직자가 문서만으로 drill을 끝낼 때 범위를 넓힌다. IdP 자체에 접근해야만 IdP를 복구할 수 있는 순환 의존성이 생기면 원격 console이나 별도 break-glass 경로를 먼저 만든다.

도입 판단은 “비밀번호가 사라졌다”에서 끝나지 않는다. **최종 HTTPS origin을 처음부터 고정하고, 최소 두 개의 관리자 passkey와 제한된 CLI 복구 경로를 준비하며, client session 폐기와 backup 복원을 실제로 시험해야 한다.** 이 조건을 지키면 Pocket ID의 단순함은 장점이다. 지키지 않으면 단순한 IdP가 조직의 모든 서비스에 공통된 단일 잠금 지점이 된다.

## 1차 자료

- [pocket-id/pocket-id 공식 저장소](https://github.com/pocket-id/pocket-id)
- [Pocket ID 설치 문서](https://pocket-id.org/docs/setup/installation)
- [첫 관리자 설정](https://pocket-id.org/docs/setup/first-admin)
- [패스키 상실과 계정 복구](https://pocket-id.org/docs/troubleshooting/account-recovery)
- [백업·복원 문서](https://pocket-id.org/docs/setup/backups)
- [OIDC client 설정](https://pocket-id.org/docs/guides/clients)
- [OIDC endpoint와 token 동작](https://pocket-id.org/docs/reference/oidc)
- [REST API와 API key](https://pocket-id.org/docs/api)
- [Pocket ID v3.2.0 릴리스](https://github.com/pocket-id/pocket-id/releases/tag/v3.2.0)
