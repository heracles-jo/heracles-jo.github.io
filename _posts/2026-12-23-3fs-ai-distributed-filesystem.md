---
title: "3FS AI 분산 파일 시스템: 체크포인트·KV 캐시 운영 기준"
description: "DeepSeek 3FS의 RDMA·FoundationDB·CRAQ·EC 구조를 분석하고 AI 학습 체크포인트와 KV 캐시 스토리지의 성능, 복구, 보안, PoC 기준을 정리한다."
author: heracles-jo
date: 2026-12-23 08:35:00 +0900
categories: [AI Infrastructure, Data Engineering]
tags: [3fs, distributed-storage, ai-infrastructure, rdma, kv-cache]
image:
  path: https://heracles-jo.github.io/assets/img/posts/3fs-ai-distributed-filesystem/cover.svg
  alt: "3FS로 AI 학습 체크포인트와 KV 캐시를 운영할 때 성능, 복구, 보안을 검증하는 구조"
---

GPU 클러스터의 스토리지 병목은 평균 읽기 속도 하나로 설명되지 않는다. 학습 작업은 수분 간격으로 테라바이트급 체크포인트를 몰아서 쓰고, 평가 작업은 여러 체크포인트를 동시에 읽는다. 추론에서는 수십만 토큰 문맥의 KV 캐시가 작은 블록 단위로 반복 조회된다. 데이터 전처리까지 같은 저장 계층을 공유하면 순차 I/O, 무작위 I/O, 메타데이터 요청, 장애 복구 트래픽이 한꺼번에 겹친다.

[deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)는 이 문제를 현대 SSD와 RDMA 네트워크에 맞춘 공유 분산 파일 시스템으로 푼다. POSIX에 익숙한 FUSE 경로를 유지하면서 성능이 필요한 데이터 I/O는 공유 메모리와 RDMA로 우회하고, 메타데이터는 FoundationDB transaction에 맡긴다. 데이터는 CRAQ 기반 chain replication 또는 erasure coding으로 배치한다. 흥미로운 점은 단순한 “빠른 파일 시스템”이 아니라 **학습 체크포인트, 대규모 데이터 처리, 추론 KV 캐시를 하나의 스토리지 설계로 연결했다는 것**이다.

그러나 프로젝트가 제시하는 TiB/s 수치를 그대로 구매 목록으로 바꾸면 안 된다. 3FS의 생산 환경은 고밀도 PCIe 5.0 SSD, 400Gbps RDMA NIC, 대규모 전용 노드와 운영 자동화를 전제로 한다. 더 중요한 것은 현재 기본 브랜치인 `vnext`가 erasure coding과 전용 KVCache client를 추가하는 활발한 개발선이라는 점이다. 성능 잠재력과 운영 성숙도는 따로 검증해야 한다.

2026년 12월 23일 08:45 KST 전후 GitHub Trending daily에서 3FS는 `568 stars today`, weekly에서는 `830 stars this week`로 표시됐다. 같은 시점 [GitHub API 저장소 메타데이터](https://api.github.com/repos/deepseek-ai/3FS)는 12,113 stars, 1,291 forks, 237 open issues, MIT 라이선스와 12월 21일까지 이어진 push 활동을 보여 줬다. GitHub Releases 목록에서는 정식 릴리스가 확인되지 않았다. 이 수치는 관심도와 개발 활동의 시점별 신호일 뿐 데이터 내구성이나 조직 적합성을 보증하지 않는다. 이번 실행에서는 Search Console·Analytics의 실제 검색어와 유입 데이터에 접근하지 못했으므로 선정 근거로 사용하지 않았다.

## 후보 비교: 에이전트 도구보다 AI 스토리지 계층의 빈칸을 선택했다

기존 글의 제목·description·저장소 링크와 중심 논지를 대조했다. 컴퓨터 사용 에이전트, 에이전트 스킬, 코드 리뷰, LLM 보안은 최근 클러스터에서 이미 여러 각도로 다뤘다. 반면 **AI 학습 체크포인트와 추론 KV 캐시가 공유하는 분산 파일 시스템의 설계·복구 기준**은 별도 검색 의도로 남아 있었다.

| 후보 | 확인 시점 신호 | 중복·검색 의도·장기 가치 판단 |
|---|---:|---|
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | daily 568, weekly 830, API 12,113 stars, MIT | 체크포인트·데이터 전처리·KV 캐시를 잇는 AI 스토리지 검색 의도가 기존 글과 구분돼 선택했다. |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | daily 2,494, API 8,653 stars, Apache-2.0 | 격리된 머신의 desktop·browser·terminal agent는 [컴퓨터 사용 에이전트 평가](/posts/cua-computer-use-agent-evaluation/)와 권한·격리 질문이 가깝다. |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | daily 457, API 7,753 stars, MIT | 웹 동작을 typed client로 재구성하는 의도는 기술적으로 흥미롭지만 서비스 약관·인증 우회와 재현성 범위를 신중히 다뤄야 한다. |
| [google/skills](https://github.com/google/skills) | daily 109, API 26,710 stars, Apache-2.0 | 공식 제품 스킬은 [Android Skills 검증](/posts/android-skills-agent-workflow-validation/)과 agent instruction 공급망이라는 중심 논지가 겹친다. |
| [google-research/harness2](https://github.com/google-research/harness2) | daily 516, API 32,391 stars, Apache-2.0 | 에이전트 실행·평가 계열은 최근 평가 플랫폼과 보안 회귀 글이 촘촘해 검색 의도 분리가 약하다. |

3FS는 전날 후보 비교에도 등장했지만, 당시에는 LLM 취약점 회귀 테스트라는 더 선명한 빈칸을 먼저 선택했다. 오늘은 같은 저장소를 반복 소비한 것이 아니라, **AI 인프라의 계산 계층 아래에서 체크포인트와 캐시의 경제성을 결정하는 저장 계층**을 독립 주제로 다룬다.

## 핵심 구조: POSIX 호환성과 고대역폭 경로를 한 통로에 억지로 넣지 않는다

3FS의 첫 번째 설계 판단은 FUSE를 버리지 않되 모든 데이터를 FUSE로 흘리지 않는 것이다. FUSE는 다양한 Linux kernel과 x86·ARM 환경에서 배포하기 쉽고 기존 애플리케이션이 파일 인터페이스를 그대로 사용할 수 있다. 반면 프로젝트 논문은 4KiB read에서 FUSE 동시성 한계와 memory copy 때문에 현대 RDMA NIC 대역폭을 충분히 쓰기 어렵다고 설명한다.

그래서 3FS client는 경로를 둘로 나눈다.

- **FUSE 경로**는 open, stat, rename, permission 같은 메타데이터와 일반 POSIX I/O를 담당한다.
- **USRBIO 경로**는 애플리케이션과 FUSE daemon이 공유 메모리의 I/O buffer·queue를 사용하고, daemon이 해당 buffer를 RDMA에 등록해 batched random I/O를 처리한다.
- client는 inode의 chain table 범위와 shuffle seed로 chunk 위치를 로컬에서 계산한다. 데이터 요청마다 중앙 metadata service에 placement를 묻지 않는다.
- metadata service는 stateless하게 동작하고 inode·directory entry는 FoundationDB transaction으로 저장한다.

<img src="https://heracles-jo.github.io/assets/img/posts/3fs-ai-distributed-filesystem/architecture.svg" alt="3FS의 FUSE와 USRBIO 클라이언트, FoundationDB 메타데이터, CRAQ와 erasure coding 스토리지 경로" width="1200" height="760" loading="lazy">
_그림 1. 3FS는 호환성, 메타데이터 일관성, 고대역폭 데이터 경로를 분리한다. 분리는 병목을 줄이지만 각 경로의 버전·권한·복구 상태를 함께 운영해야 한다._

이 분리는 성능 최적화 이상의 의미가 있다. kernel module로 모든 것을 구현하면 빠를 수 있지만 kernel 버전별 유지보수와 장애 영향이 커진다. 반대로 FUSE만 쓰면 배포는 쉽지만 작은 무작위 I/O의 높은 동시성을 감당하기 어렵다. 3FS는 metadata lifetime과 process 종료 신호는 FUSE에서 얻고, 실제 데이터 전송은 user-space shared memory와 RDMA로 넘긴다.

다만 이는 “POSIX 파일 시스템과 완전히 같다”는 뜻이 아니다. 논문은 read-only open의 FoundationDB write를 없애기 위해 읽기 전용 file descriptor를 영속 추적하지 않으며, 이 때문에 unlink 이후에도 열린 파일이 유지되는 전통적 POSIX 의미를 완화한다고 밝힌다. 파일 크기와 mtime도 매 write마다 commit하지 않고 client가 batch한 뒤, 정확한 값이 필요한 `fsync`나 close 시점에 chunk server를 조회해 재구성한다. 기존 워크로드가 rename·unlink·open file semantics에 민감하다면 성능 수치보다 먼저 의미 동등성을 시험해야 한다.

## CRAQ와 EC는 같은 파일 시스템 안에서 쓰기 패턴에 따라 역할이 다르다

3FS의 파일은 고정 크기 chunk로 나뉘고, 각 chunk는 chain replication 또는 erasure coding group에 배치된다. placement는 파일 생성 시 고정되며 BIBD(Balanced Incomplete Block Design)를 이용한 chain table로 정상 상태뿐 아니라 단일 노드 장애 뒤에도 부하가 특정 생존 노드에 몰리지 않도록 설계한다.

복제 경로는 CRAQ를 변형해 사용한다. head가 같은 chunk의 write를 직렬화하고 tail까지 도달하면 commit을 역방향으로 전파한다. replica는 committed version과 진행 중인 pending version을 구분하므로 write가 없을 때 어느 replica에서든 read를 처리할 수 있다. chunk overwrite는 copy-on-write로 새 block에 쓴 뒤 RocksDB metadata를 원자적으로 갱신한다.

`vnext`의 erasure coding은 공간 비용을 줄이지만 write 의미를 단순하게 유지하기 위해 제한을 둔다.

- 가득 찬 full chunk와 write-once/read-many 성격의 데이터는 EC로 전환하기 좋다.
- 부분 update는 data·parity의 분산 transaction을 피하기 위해 먼저 replication 상태로 되돌린다.
- full-chunk write는 client가 직접 encode해 EC group에 기록할 수 있다.
- 읽을 때는 replication chain의 metadata를 확인한 뒤 EC fragment를 읽으므로 추가 latency가 생길 수 있다.

이 구조는 checkpoint, dataset, KV cache처럼 큰 단위로 쓰고 여러 번 읽는 AI 데이터에 잘 맞는다. 반대로 작은 파일이 매우 많고 metadata mutation이 잦거나, 동일 chunk를 빈번히 부분 수정하는 데이터베이스형 워크로드라면 3FS의 장점이 줄어든다. 공식 논문도 metadata update 극대화와 최소 I/O latency를 목표로 삼지 않았다고 명시한다. 3FS는 범용 NAS의 자동 대체재가 아니라 **대역폭 중심 AI workload에 편향된 파일 시스템**이다.

## 프로젝트의 성능 수치는 규모의 가능성을 보여 주지만 구매 가능한 기본값은 아니다

공식 README와 논문은 240개 storage node의 production cluster를 제시한다. 각 노드는 96-core CPU, 1.1TiB가 넘는 DRAM, 20개의 30.72TB PCIe 5.0 SSD, 2개의 400Gbps RDMA NIC를 사용한다. 해당 환경에서 하루 평균 aggregate read는 0.96TiB/s, peak는 4.67TiB/s, average write는 0.25TiB/s이며 checkpoint 시점에는 약 20분마다 수초 동안 3TiB/s 안팎의 write burst가 관측됐다고 설명한다.

전용 KV cache instance는 더 큰 숫자를 제시한다. 약 300개 node와 100PiB 규모에서 하루 평균 6.3TiB/s, peak 10.8TiB/s read, request당 median read latency 14.7ms를 보고한다. 캐시 hit rate와 TTL 역시 프로젝트의 특정 DeepSeek 모델·traffic·block format·capacity에서 관측한 값이다. 이 결과는 SSD를 KV cache 계층으로 사용할 수 있다는 강한 증거지만 다음 조건을 분리하지 않으면 재현성이 없다.

1. GPU node와 storage node 사이의 실제 RDMA topology와 oversubscription
2. checkpoint burst, dataloader, KV cache가 동시에 만드는 read/write mix
3. model별 KV block 크기와 request batch 크기
4. client NIC·PCIe·NUMA 배치와 registered memory 한도
5. SSD steady-state 성능, overprovisioning, wear와 garbage collection
6. recovery·rebalance·scrub 중 foreground P95/P99 latency

[llama-swap의 로컬 모델 수명주기](/posts/llama-swap-local-model-lifecycle/)에서 VRAM 회수와 cold start를 함께 봐야 했듯, 분산 KV cache도 hit rate 하나로 평가하면 안 된다. SSD cache hit로 절약한 GPU 계산량에서 RDMA 전송, storage node, cache lookup, miss fallback과 운영 인력을 뺀 **end-to-end 비용**을 비교해야 한다. 캐시가 95% 맞아도 tail latency가 generation path를 지연하거나 장애 때 miss storm이 GPU에 몰리면 서비스 SLO는 나빠질 수 있다.

학습 쪽도 같다. [Marin의 오픈 모델 학습 재현성](/posts/marin-open-model-training-reproducibility/)에서 experiment graph만큼 데이터 계보와 checkpoint 복구가 중요했던 것처럼, 3FS 전환은 “체크포인트를 빨리 썼다”로 끝나지 않는다. checkpoint manifest, optimizer shard, 완료 marker, atomic rename, 재시작 시 읽은 version과 손상 검사를 하나의 계약으로 검증해야 한다.

## 장애 복구에서 가장 중요한 질문은 서버가 돌아왔는지가 아니라 데이터가 다시 신뢰 가능한가다

논문에 따르면 storage node가 unavailable이 되면 cluster manager가 chain 순서를 바꾸고, client request의 chain version이 오래됐을 경우 server가 거부해 routing 정보를 새로 받게 한다. 복제 node가 돌아오면 predecessor를 source of truth로 삼아 metadata를 비교하고 stale·missing chunk를 동기화한다. EC는 생존 data·parity fragment로 missing block을 재구성한다.

공식 production 사례에서는 약 25TiB의 replicated data를 가진 SSD 교체 뒤 foreground I/O와 recovery를 병행하며 약 108분에 복구했다고 보고한다. 유용한 신호지만 조직의 RTO·RPO를 대신하지는 않는다. 장애 영역과 chain placement가 다르고, disk utilization·foreground load·network 여유가 다르면 복구 시간도 달라진다.

특히 12월 22일 등록된 공개 issue #524는 데이터 block이 손상됐지만 chunk metadata와 저장된 checksum 값이 정상 replica와 같을 때 metadata 비교 기반 resync가 해당 chunk를 건너뛸 수 있다고 보고한다. 작성자는 두 정상 replica가 있어도 target이 `OFFLINE`과 `SERVING-UPTODATE` 사이를 반복하는 재현을 제시했다. 이는 아직 open issue의 보고이며 upstream이 확인한 보안 공지나 정식 결론으로 단정할 수 없다. 그럼에도 PoC에서 반드시 확인할 실패 모드를 선명하게 보여 준다.

- data block을 의도적으로 손상시킨 뒤 checksum mismatch가 탐지되는가?
- 탐지 뒤 해당 chunk가 정상 replica에서 실제로 다시 복사되는가?
- target이 `UPTODATE`로 복귀하기 전에 content verification이 수행되는가?
- background verify, foreground read, resync metric과 alert가 같은 incident로 연결되는가?
- heavy full sync 외에 국소 repair가 가능한가?

[OLake CDC 복구 글](/posts/olake-iceberg-cdc-replication/)에서 checkpoint가 존재하는 것과 정확히 이어서 처리하는 것이 달랐던 것처럼, 분산 파일 시스템도 resync 완료 상태와 byte-level 무결성은 다른 증거다. 운영팀은 상태 이름을 신뢰하기보다 손상 주입과 hash 비교로 복구 계약을 검증해야 한다.

## 보안 경계: RDMA 내부망이라고 인증·ACL 결함의 영향이 사라지지 않는다

3FS는 storage, metadata, management, FUSE client, FoundationDB, monitoring WebUI처럼 여러 서비스로 나뉜다. Docker 문서의 예시는 RDMA device, `IPC_LOCK`, 높은 `nofile`, FUSE의 `SYS_ADMIN`, storage의 `io_uring` syscall 허용을 요구한다. 단일 host demo에서는 편의를 위해 seccomp·AppArmor 완화 예시도 사용한다. 이것을 production manifest로 복사하면 container 경계가 크게 약해진다.

최소한 다음 네 영역을 분리해야 한다.

- **데이터 plane**: storage node와 승인된 client만 RDMA endpoint에 접근한다.
- **관리 plane**: mgmtd·admin CLI는 별도 관리망, 강한 인증, 변경 승인과 감사 로그를 사용한다.
- **metadata plane**: FoundationDB cluster file과 service credential을 workload container에 노출하지 않는다.
- **관측 plane**: WebUI·ClickHouse metric은 loopback 또는 인증 proxy 뒤에 두고 default token을 제거한다.

12월 19일 공개된 open issue들은 이 경계를 더 엄격히 볼 이유를 준다. issue #495는 core shutdown RPC에 authorization 검사가 빠져 도달 가능한 peer가 daemon 종료를 유발할 수 있다고 보고했고, #493은 `..` 경로 해석에서 child ACL을 parent에 잘못 적용해 parent execute permission 우회와 ACL cache 오염 가능성을 제시했다. #494는 기존 token invalidation 뒤 secondary token이 남는 문제를 보고한다. 역시 open issue의 재현 보고이므로 수정 여부와 영향 범위는 도입 시 고정한 commit에서 다시 확인해야 한다.

실무적인 대응은 명확하다. 공개망에서 차단하는 것만으로 끝내지 말고, management RPC allowlist, mTLS 또는 동등한 service identity, host firewall, least-privilege token, ACL regression suite를 둔다. upgrade 전에 `../` traversal, revoked token, unauthenticated shutdown, 임의 host file mapping 같은 재현 test를 실행한다. 보안 수정 commit을 확인하지 못한 `vnext` snapshot을 production data plane에 바로 올리는 선택은 피해야 한다.

## 3FS가 맞는 경우와 기존 선택지가 더 나은 경우

3FS가 설득력 있는 조직은 다음 조건에 가깝다.

- 수십~수백 GPU node가 공유하는 checkpoint·dataset I/O가 실제 병목이다.
- NVMe SSD와 RDMA network를 이미 운영하며 NUMA·NIC·firmware 문제를 진단할 인력이 있다.
- 대형 immutable 또는 append 중심 파일이 많고 작은 metadata mutation 비중은 낮다.
- FoundationDB, chain placement, disk recovery와 checksum scrub을 24시간 운영할 플랫폼 팀이 있다.
- KV cache를 DRAM 밖으로 확장했을 때 절감되는 GPU 비용이 storage cluster TCO보다 크다.

반대로 object storage와 local NVMe staging으로 요구를 충족하거나, checkpoint 빈도가 낮고 cluster 규모가 작으며, managed parallel file system의 지원 계약이 더 중요하다면 3FS는 과할 수 있다. Lustre·BeeGFS·DAOS·CephFS·상용 NVMe 파일 시스템과 비교할 때 기능 목록보다 **현재 조직이 이미 운영할 수 있는 failure domain과 support model**을 봐야 한다.

[vLLM Ascend 배포 검증](/posts/vllm-ascend-llm-serving-validation/)에서 CUDA 바깥 추론의 가치는 accelerator 이름이 아니라 모델·operator·runtime 조합의 회귀 검증에 달려 있었다. 3FS도 같다. “RDMA와 SSD가 있으니 빠르다”가 아니라 client, NIC, metadata DB, storage daemon, placement, workload block size가 하나의 검증된 조합이어야 한다.

## PoC는 fio 최고점이 아니라 장애가 섞인 실제 작업으로 설계한다

처음부터 전체 dataset과 checkpoint를 옮기지 말고 다음 순서로 범위를 늘리는 편이 안전하다.

1. **workload trace 수집**: 파일 크기, open·rename·unlink 패턴, batch 크기, checkpoint 주기, read/write concurrency를 기록한다.
2. **의미 동등성 test**: atomic rename, read-only open 뒤 unlink, concurrent writer, `fsync`, permission과 ACL 동작을 기존 파일 시스템과 비교한다.
3. **shadow read**: 원본을 유지한 채 일부 dataset·checkpoint를 3FS에 복제하고 byte hash와 read latency를 비교한다.
4. **checkpoint canary**: 작은 학습 job에서 write 완료 시간뿐 아니라 재시작 성공, optimizer state 일치와 rollback 시간을 측정한다.
5. **KV cache 제한 도입**: 한 모델·한 traffic slice에서 hit rate, GPU recompute, P99 latency, network·SSD 비용을 함께 본다.
6. **장애 주입**: SSD 손상, storage process kill, RDMA link 단절, FoundationDB failover, stale chain version, disk full과 checksum corruption을 시험한다.
7. **upgrade rehearsal**: 고정 commit 사이 rolling upgrade, config rollback, chain table 변경과 client version skew를 검증한다.

<img src="https://heracles-jo.github.io/assets/img/posts/3fs-ai-distributed-filesystem/poc-gates.svg" alt="3FS 도입 전에 워크로드 적합성, 성능 재현, 무결성 복구, 보안 운영을 검증하는 PoC 게이트" width="1200" height="760" loading="lazy">
_그림 2. 성능 재현만 통과해도 도입 준비가 끝난 것이 아니다. checksum 손상 복구와 관리 plane 보안까지 통과한 뒤 제한된 workload부터 승격해야 한다._

PoC의 중단 기준도 미리 정해야 한다. recovery 중 P99가 SLO를 반복적으로 넘거나, checksum mismatch가 자동 repair로 이어지지 않거나, checkpoint restart 결과가 일치하지 않거나, 관리 RPC를 충분히 격리할 수 없다면 기존 시스템을 유지해야 한다. 필요한 병목만 local NVMe cache, checkpoint sharding, object storage multipart tuning, dataloader prefetch로 줄이는 편이 총위험이 낮을 수 있다.

3FS의 장기 가치는 특정 benchmark 숫자보다 설계의 연결성에 있다. 파일 인터페이스를 유지하면서 고대역폭 I/O를 분리하고, 복제와 EC를 workload 특성에 맞춰 섞으며, checkpoint와 KV cache를 같은 storage fabric에 올린다. 이는 AI 인프라에서 storage가 GPU의 보조 장치가 아니라 **학습 재시작 시간, 추론 cache 경제성, 장애 영향 범위를 결정하는 독립 플랫폼**이라는 점을 보여 준다.

도입 판단도 그 수준에서 내려야 한다. 평균 bandwidth가 아니라 실제 job completion time, recovery 중 tail latency, byte-level 무결성, ACL·관리 plane 보안, upgrade 비용과 운영 인력을 함께 측정해야 한다. 이 조건을 충족하면 3FS는 대규모 AI workload의 계산과 저장 사이 병목을 줄일 수 있다. 충족하지 못하면 높은 처리량을 얻는 대신 더 복잡하고 더 넓은 단일 장애 영역을 만드는 선택이 된다.

## 1차 자료

- [DeepSeek 3FS 공식 저장소와 README](https://github.com/deepseek-ai/3FS)
- [3FS 논문: A High-Bandwidth Distributed File System for AI Infrastructure](https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf)
- [BIBD 기반 CR·EC data placement 문서](https://github.com/deepseek-ai/3FS/tree/vnext/deploy/data_placement)
- [3FS KVCache client 문서](https://github.com/deepseek-ai/3FS/tree/vnext/src/client/kvcache/lib)
- [3FS container·single-host demo 운영 문서](https://github.com/deepseek-ai/3FS/blob/vnext/docker/README.md)
- [checksum 손상 replica resync 관련 open issue #524](https://github.com/deepseek-ai/3FS/issues/524)
- [shutdown RPC authorization 관련 open issue #495](https://github.com/deepseek-ai/3FS/issues/495)
- [`..` 경로 ACL 해석 관련 open issue #493](https://github.com/deepseek-ai/3FS/issues/493)
- [MIT LICENSE](https://github.com/deepseek-ai/3FS/blob/vnext/LICENSE)

기능, 성능, 저장소 활동, issue와 Trending 수치는 2026년 12월 23일 KST 공개 자료 스냅샷이다. open issue는 프로젝트의 확정 판정이 아니라 공개 재현 보고이므로, 실제 도입 전에는 고정한 commit과 자체 workload·failure injection으로 수정 여부와 영향 범위를 다시 검증해야 한다.
