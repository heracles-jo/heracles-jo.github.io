---
title: "NetBird 제로 트러스트 네트워크: 사용자·서버·AI 에이전트 접근 정책 설계"
description: "NetBird에서 OIDC 사용자, 서버와 AI 에이전트를 분리하고 group policy, routing peer, DNS, audit log와 셀프호스트 control plane 복구를 설계하는 기준을 정리한다."
author: heracles-jo
date: 2026-12-19 08:15:00 +0900
categories: [Networking, Security]
tags: [netbird, zero-trust, wireguard, network-access-control, self-hosting]
image:
  path: https://heracles-jo.github.io/assets/img/posts/netbird-zero-trust-agent-network-access/cover.svg
  alt: "NetBird OIDC identity와 group policy가 사용자 서버 AI 에이전트를 WireGuard overlay와 routing peer에 연결하는 제로 트러스트 구조"
---

AI 에이전트에 사내 API와 운영 서버 접근권을 줄 때 가장 위험한 설계는 “VPN에 연결됐으니 내부망을 쓸 수 있다”는 전제다. 사람은 브라우저에서 OIDC 로그인을 하고 MFA를 통과하지만, headless agent는 setup key나 service credential로 등록된다. 사람의 laptop, production server, CI runner와 장시간 실행 agent가 같은 flat network와 `All` group에 들어가면 한 구성요소의 침해가 전체 peer로 번진다.

[netbirdio/netbird](https://github.com/netbirdio/netbird)는 WireGuard peer-to-peer overlay와 중앙 access control을 결합한다. client는 policy를 받고 ICE·STUN으로 direct path를 찾으며 실패하면 relay를 쓴다. 사용자·machine·AI agent를 identity로 연결하는 방향도 제시한다. 2026년 12월 19일 KST 공식 자료 기준 스냅샷이며 과거 Trending 순위를 주장하지 않는다.

## zero trust의 첫 단계는 기본 허용을 제거하는 일이다

NetBird 문서는 policy가 없으면 peer 간 통신을 허용하지 않는 deny-by-default 원칙을 설명한다. 하지만 onboarding 편의를 위해 새 account에 `All → All`, 모든 protocol을 허용하는 Default policy가 생성될 수 있고, 공식 문서도 production zero trust를 사실상 무력화하므로 대체 policy를 만든 뒤 제거하라고 경고한다.

<img src="https://heracles-jo.github.io/assets/img/posts/netbird-zero-trust-agent-network-access/identity-policy-path.svg" alt="OIDC 사용자와 setup key 기반 서버 AI 에이전트가 서로 다른 NetBird group과 정책을 거쳐 peer 또는 private resource에 접근하는 구조" width="1200" height="760" loading="lazy">
_그림 1. network membership을 access 권한으로 보지 말고 identity·peer role·destination·port를 별도 group과 policy로 결합한다._

현재 connection을 inventory한 뒤 `user-sre` 같은 OIDC 역할, `peer-managed-laptop`·`peer-ai-agent` 같은 장치, `res-prod-db`·`res-dns` 같은 자원 group을 분리한다. source→destination, protocol·port·posture와 emergency access 만료를 명시한 replacement를 만든 뒤 Default policy를 제거한다. UI에서 group이 한 목록에 보여도 사람의 조직 소속과 device 역할은 다른 신호다.

[SimpleX의 메타데이터 최소화 분석](/posts/github-trending-simplex-private-messaging-network/)처럼 암호화 tunnel은 통신 내용을 보호하지만 누가 어떤 endpoint와 연결되는지에 대한 운영 책임까지 없애지 않는다. overlay 내부에서 정책과 log가 약하면 “외부에 노출되지 않았다”는 사실만 남는다.

## OIDC의 `sub`와 group sync를 권한 원장으로 다룬다

self-hosted generic OIDC 문서는 `sub`를 사용자 identity의 unique primary key로 요구하고, email·name을 표시와 알림용 권장 claim으로 설명한다. group sync는 선택 기능이며 IdP의 `groups`, `roles`, `memberOf` 같은 array claim을 NetBird group으로 동기화할 수 있다.

email rename에 흔들리지 않도록 policy와 audit은 issuer+`sub`를 기준으로 한다. IdP mapper·scope, group namespace, membership 제거 반영 시점, token expiry·사용자 disable 때 기존 session과 break-glass MFA를 검증한다. `engineering` 하나로 production을 열지 말고 직무 group, **승인된 peer**, 구체적 resource와 posture를 함께 확인한다.

self-hosted edition 경계도 계약에 넣는다. 공식 guide는 audit event와 posture check는 Community Edition에 포함되지만 IdP provisioning, traffic events·streaming 등 일부 기능은 commercial license가 필요할 수 있다고 구분한다.

## AI 에이전트는 사용자 계정도 서버 계정도 아니다

headless agent는 사람이 login한 laptop과 다르게 장시간 실행되고, prompt·tool call에 따라 목적지가 바뀌며, 외부 model이나 plugin 입력에 영향을 받을 수 있다. 따라서 서버에 설치된 NetBird client라는 이유로 일반 infrastructure group에 넣지 않는다.

agent에는 owner, workload·environment, setup key 만료·사용 횟수, 실행 host, destination·port, privileged action 승인, kill switch와 session log를 붙인다. 문서 검색 agent는 vector DB와 object gateway만, 배포 agent는 Git·deployment API만 허용한다. SSH도 제한된 target으로 좁히고 application credential을 별도로 요구한다. [OpenBao 시크릿 관리 전환](/posts/openbao-secrets-management-migration/)처럼 NetBird 등록은 application token을 대체하지 않는다.

setup key는 자동 등록 수단이지 영구 공유 비밀번호가 아니다. reusable key의 group, expiry와 사용 횟수를 제한하고 environment별로 분리한다. image에 key를 bake하지 말고 secret manager에서 일회성으로 주입하며, 등록 후 key 유출이 확인되면 key와 생성된 peer를 함께 추적해 폐기한다.

## routing peer는 편리한 gateway이자 큰 blast radius다

NetBird의 Network object는 client를 설치할 수 없는 VPC·LAN·database·domain resource를 routing peer 뒤에 둔다. 공식 문서 기준 routing peer는 source packet을 WireGuard로 받은 뒤 host kernel의 forwarding과 firewall을 거쳐 private destination으로 보낸다. 기본 masquerade가 켜지면 destination은 routing peer의 LAN address를 source로 보고, 끄면 원래 NetBird IP의 return route가 필요하다.

[tailcat의 제어 평면 없는 WireGuard 터널](/posts/tailcat-control-plane-free-wireguard-tunnel/)이 일회성 연결의 작은 운영 표면을 보여 줬다면, NetBird routing peer는 지속적인 policy distribution과 private network gateway를 제공하는 대신 중앙 state와 gateway 운영 책임을 가진다. 두 도구를 “둘 다 WireGuard”라는 이유로 같은 용도에 놓으면 안 된다.

routing policy와 gateway 자체 접근을 분리하고, destination·port, masquerade·return route, forwarding·firewall·MTU와 failover를 검증한다. 하나의 gateway가 dev·prod·office·exit를 모두 맡지 않도록 trust zone별로 나눈다. [Cilium eBPF 네트워킹 전환](/posts/cilium-ebpf-networking-migration/)처럼 dashboard policy와 host의 route·firewall을 같은 incident timeline으로 연결해야 한다.

## DNS는 별도 허용과 관측이 필요한 데이터 경로다

NetBird는 peer별 local resolver를 두고 match domain에 따라 지정 nameserver로 query를 보낼 수 있다. private service를 IP로는 연결하지만 hostname으로 실패하는 문제는 tunnel 장애처럼 보인다. 특히 routed network에서 internal DNS server에 UDP/TCP 53 접근 policy가 없거나, match domain·search domain이 겹치거나, routing peer의 resolver가 다른 split horizon을 보면 application만 실패한다.

automatic domain과 internal namespace, match domain·nameserver group, UDP/TCP 53, routing peer와 client-side resolution, TTL·failover propagation을 명시한다. domain resource의 DNS answer가 policy 의미를 바꿀 수 있으므로 넓은 wildcard보다 owner, suffix와 resolver를 관리한다.

## audit log는 configuration history와 traffic evidence를 구분한다

공식 Audit Events 문서는 peer·user join, group, setup key, system setting과 access policy 변경을 management event로 기록한다고 설명한다. 이것은 “누가 policy를 바꿨는가”를 확인하는 데 유용하지만 모든 packet 또는 application action의 증거와 같지 않다. traffic event 기능, SIEM streaming과 edition 조건을 따로 확인해야 한다.

최소 alert는 broad `All` policy, production group 변경, reusable setup key 생성·급증, routing peer·DNS, admin·OIDC claim과 backup key 접근을 포함한다.

self-hosted audit store의 encryption key도 복구 자산이다. 공식 문서는 key가 손상되거나 사라지면 event의 사용자 이름과 email이 `unknown`으로 표시될 수 있다고 경고한다. log file만 보존하고 key를 잃으면 forensic 가치가 떨어진다.

## identity 또는 control plane 침해를 별도 사고로 연습한다

IdP administrator가 탈취되면 공격자는 기존 사용자를 흉내 내는 데 그치지 않고 group claim과 MFA 정책을 바꿔 새 권한 경로를 만들 수 있다. NetBird administrator나 management API credential이 탈취되면 peer group, access policy, setup key, route·DNS를 직접 수정할 수 있다. 두 사고는 tunnel key 하나를 폐기하는 것으로 끝나지 않는다. 먼저 IdP issuer·client, NetBird admin session과 API token, reusable setup key를 동결하고 변경 창구를 break-glass 계정으로 제한한다. 그다음 broad policy와 최근 생성 peer·route·DNS·routing peer를 known-good inventory와 비교한다.

격리는 control plane을 무조건 끄는 것과 다르다. 기존 peer가 마지막 policy와 tunnel을 유지하는지, management 연결 단절이 신규 연결·relay·DNS에 어떤 영향을 주는지 고정한 release에서 시험해야 한다. production destination의 host firewall과 application credential을 별도 kill switch로 준비하면 의심스러운 overlay policy가 남아 있어도 핵심 자원을 차단할 수 있다. agent는 job scheduler에서 멈추고 application token을 회전하며, peer 삭제만으로 실행 중인 workload가 가진 다른 credential까지 무효화됐다고 가정하지 않는다.

복구 순서는 신뢰 원장을 먼저 세우는 쪽이 안전하다. 깨끗한 IdP client와 admin identity를 만든 뒤 known-good backup으로 management state를 격리 환경에 복원하고, policy·group·setup key·DNS·route diff를 승인한다. 이후 server와 routing peer, managed laptop, agent 순서로 재등록 또는 key rotation을 진행한다. 모든 peer를 한 번에 재가입시키면 공격자가 만든 device와 정상 device를 구분할 증거를 잃으므로 owner, device fingerprint, 최초 등록 시각과 attestation을 기준으로 batch를 나눈다.

## self-host control plane은 domain·database·encryption key를 함께 복구한다

NetBird management service는 account, peer, group, policy, route·Network, DNS, setup key와 audit state를 보유한다. 공식 backup 문서는 data directory를 잃으면 모든 client를 재등록해야 할 수 있다고 설명하며, combined setup에서는 install config, `.env` 또는 secret store, `/var/lib/netbird` volume과 reverse proxy 관련 파일을 백업 대상으로 든다. PostgreSQL·MySQL을 외부 store로 사용하면 그 database도 별도 도구로 보존해야 한다.

<img src="https://heracles-jo.github.io/assets/img/posts/netbird-zero-trust-agent-network-access/control-plane-recovery.svg" alt="NetBird 셀프호스트 control plane의 설정 데이터베이스 암호화 키 DNS domain을 백업하고 새 서버에서 복원 검증하는 흐름" width="1200" height="760" loading="lazy">
_그림 2. database 사본만으로는 충분하지 않다. 같은 domain, management state, 암호화·auth secret과 proxy 설정이 함께 있어야 peer 재등록 없이 복구할 수 있다._

backup은 private key처럼 암호화해 off-host에 둔다. 새 host에 config·store·secret을 복원하고 같은 domain으로 연결한 뒤 account·policy·DNS, peer 재접속, direct·relay, user·agent·routing peer의 allow·deny와 audit actor를 확인한다. planned failover와 갑작스러운 loss의 RTO도 따로 측정한다. domain이 바뀌면 client와 relay endpoint, 인증서와 OIDC redirect까지 달라진다. [iroh의 key-addressed networking](/posts/github-trending-iroh-key-addressed-networking/)과 달리 NetBird self-host public domain은 복구 계약의 일부다.

복구 증거는 screenshot보다 diff와 연결 시험이어야 한다. backup 시점의 account·peer·group·policy·route·DNS·setup key 목록과 hash, IdP client 설정, secret version을 manifest로 남긴다. 복원 뒤에는 허용 fixture와 함께 반드시 금지 fixture를 실행한다. 퇴사 사용자, 폐기한 setup key, 격리 agent, dev peer에서 production DB, routing peer를 우회한 private subnet 접근이 실패해야 한다. 동시에 audit actor가 issuer+`sub`로 해석되고 변경 전후 시각이 SIEM과 맞는지 확인한다.

침해 복구 완료 조건은 UI가 열리는 것이 아니다. 승인된 peer만 재접속하고, 이전 admin·setup key·OIDC session이 거부되며, policy와 DNS가 manifest와 일치하고, routing peer를 통한 허용·차단 경로가 모두 재현돼야 한다. packet·application log, IdP sign-in, NetBird management event와 host firewall 기록을 같은 incident ID로 묶으면 누가 권한을 만들고 실제로 어느 destination에 도달했는지 설명할 수 있다.

## 단계적 도입 기준

개발 API와 관리된 laptop부터 시작해 CI·agent와 dev routing peer를 추가한다. production은 Default 제거 후 allow·deny fixture, issuer+`sub` offboarding, agent owner·key·kill switch, gateway failover, DNS UDP/TCP 53, audit actor와 같은 domain·key 기반 restore가 통과한 뒤 연다. shared reusable key, 환경 wildcard, DB만 있는 backup 중 하나라도 남으면 중단한다.

NetBird의 가치는 tunnel 자동화에서 끝나지 않는다. **OIDC identity, machine 역할, agent의 좁은 권한, resource와 routing·DNS를 하나의 정책으로 설명하고 복구할 때** zero trust가 된다. 연결 성공보다 금지 경로가 차단되고 control plane 장애 뒤 정책이 돌아오는지가 최종 판정이다.

## 1차 자료

- [NetBird 공식 저장소와 architecture 개요](https://github.com/netbirdio/netbird)
- [Generic OIDC Provider with NetBird Self-Hosted](https://docs.netbird.io/selfhosted/identity-providers/generic-oidc)
- [Understanding Groups and Access Policies](https://docs.netbird.io/manage/access-control)
- [Implementing Zero Trust with NetBird](https://docs.netbird.io/use-cases/security/implement-zero-trust)
- [How Routing Peers Work](https://docs.netbird.io/manage/networks/how-routing-peers-work)
- [DNS in NetBird](https://docs.netbird.io/manage/dns), [Audit Events Logging](https://docs.netbird.io/manage/activity)
- [Back Up and Restore Your Self-Hosted NetBird Installation](https://docs.netbird.io/selfhosted/maintenance/backup)

기능·edition·복구 절차는 2026년 12월 19일 KST 공식 자료 스냅샷이다. 배포 시 고정한 release와 identity provider·store 문서를 다시 확인해야 한다.
