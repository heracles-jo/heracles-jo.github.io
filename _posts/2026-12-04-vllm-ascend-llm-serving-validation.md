---
title: "vLLM Ascend 배포: CUDA 밖 LLM 서빙의 호환성·성능 검증"
description: "vLLM Ascend에서 모델·연산자·CANN·분산 추론 조합의 정확도, 지연 시간, 장애 복구를 CUDA 기준선과 비교해 운영 배포하는 검증 방법을 정리한다."
author: heracles-jo
date: 2026-12-04 12:40:00 +0900
categories: [AI Infrastructure, Platform Engineering]
tags: [vllm-ascend, llm-serving, ascend-npu, hardware-portability, distributed-inference]
image:
  path: https://heracles-jo.github.io/assets/img/posts/vllm-ascend-llm-serving-validation/cover.svg
  alt: "vLLM Ascend의 모델 연산자 CANN NPU 분산 추론 호환성과 성능 검증"
---

LLM 서버가 OpenAI 호환 API를 열고 첫 토큰을 반환했다고 하드웨어 이식이 끝난 것은 아니다. 같은 모델 이름이라도 attention, quantization, KV cache, sampling과 collective communication 구현이 달라지면 출력 품질과 메모리, tail latency가 달라진다. CUDA에서 검증한 vLLM 설정을 NPU에 그대로 옮겼을 때 조용한 fallback이나 unsupported operator, 분산 hang이 남을 수 있다. **CUDA 밖의 LLM 서빙은 모델×연산자×runtime×분산 topology의 동등성을 승인하는 작업**이다.

[vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)는 Huawei Ascend NPU에서 vLLM을 실행하기 위한 community-maintained hardware plugin이다. 공식 문서는 vLLM, PyTorch·torch-npu, CANN과 driver의 호환 조합, 지원 기능과 모델, container·source 설치, tensor·data·expert parallel 배포를 안내한다. plugin 구조는 상위 vLLM API와 scheduler 생태계를 재사용할 수 있게 하지만 backend별 kernel과 compiler·collective의 차이를 없애지는 않는다.

2026년 12월 19일 KST 확인 시점에 저장소는 3,519 stars와 3,080 forks, Apache-2.0 라이선스를 표시했고 당일에도 문서와 코드 변경이 이어졌다. 최근 정식 릴리스는 12월 8일의 `v0.30.0.post2`였다. 이 값은 **백필 검증 시점의 공개 스냅샷**이며 2026년 12월 4일 GitHub Trending의 정확한 순위나 당시 인기도를 뜻하지 않는다. 활동량은 생태계 신호일 뿐 특정 모델의 배포 적합성을 보장하지 않는다.

## 호환성은 네 개의 버전 축을 함께 고정해야 한다

Python package 하나만 pin해서는 재현할 수 없다. 다음 축을 하나의 manifest에 둔다.

1. model repository와 revision, tokenizer, remote code와 config
2. vLLM core와 vllm-ascend plugin의 호환 version
3. PyTorch·torch-npu, CANN toolkit·kernel package와 driver·firmware
4. NPU SKU, card 수, HCCL topology, container image와 OS kernel

공식 version matrix를 출발점으로 삼되 설치 가능한 조합과 특정 모델이 정확하고 빠른 조합을 구분한다. nightly 기능은 별도 lane에서 승격하고 container digest와 host driver·CANN 계약을 기록한다.

[Modular MAX의 하드웨어 이식성 검증](/posts/modular-max-hardware-portable-ai-inference/)처럼 plugin은 backend 차이를 adapter 아래로 옮길 뿐 제거하지 않는다. 지원 표보다 실제 model revision과 request 분포의 증거가 중요하다.

<img src="https://heracles-jo.github.io/assets/img/posts/vllm-ascend-llm-serving-validation/architecture.svg" alt="vLLM API scheduler와 Ascend plugin torch-npu CANN kernel HCCL NPU 계층의 검증 구조" width="1200" height="760" loading="lazy">
_문제의 위치를 API, scheduler, plugin, operator, compiler·runtime, collective와 hardware로 나눠야 fallback과 성능 회귀를 찾을 수 있다._

## 모델 지원은 로드 성공보다 연산자 경로와 출력 동등성으로 판정한다

같은 architecture도 rope scaling, attention, multimodal, MoE, speculative decoding과 quantization에 따라 operator가 달라진다. 느린 구현이나 다른 precision으로 조용히 fallback하면 서비스는 살아 있어도 비용과 품질 목표가 무너진다.

모델 승인표에는 다음을 별도 열로 둔다.

| 항목 | 검증 내용 | 실패 예시 |
|---|---|---|
| 구조 | attention·MoE·multimodal·long context 경로 | 특정 layer에서 shape·layout 불일치 |
| dtype | BF16·FP16·FP8·INT8 등 실제 실행 precision | 요청한 quantization이 고정밀도로 fallback |
| KV cache | dtype, block size, prefix cache, eviction | 긴 context에서 손상·OOM·cache hit 저하 |
| sampling | greedy, temperature, top-p/k, stop·logprobs | seed 고정에도 token 선택이 비정상적으로 갈림 |
| serving | streaming, batching, LoRA, guided decoding | 단일 요청은 성공하지만 동시성에서 hang |

정확도 비교는 작은 deterministic prompt의 greedy token·logprob 차이, task metric, code·한국어·긴 context와 tool call fixture로 계층화한다. 모든 token이 같을 필요는 없지만 차이가 커지는 지점과 업무 metric 허용 범위는 설명할 수 있어야 한다.

[OpenVINO의 CPU·GPU·NPU 검증](/posts/openvino-edge-ai-inference-validation/)에서 raw tensor diff와 task metric을 함께 봤듯, Ascend에서도 API 200과 텍스트 유사도만으로 정확성을 결론 내리지 않는다. layer 또는 operator 단위의 작은 fixture를 두면 full-model 출력이 갈렸을 때 attention, normalization, quantization, collective 중 어디서 시작됐는지 좁힐 수 있다.

## CANN과 custom operator는 공급망이자 회귀 단위다

CANN update는 kernel뿐 아니라 graph compile, memory, precision과 error handling을 바꾼다. driver·firmware가 맞지 않으면 설치 뒤 runtime error, device reset, collective timeout이 날 수 있다.

운영 image에는 wheel 목록보다 넓은 manifest를 남긴다.

- image digest, OS·kernel, NPU driver·firmware와 CANN version
- PyTorch·torch-npu·vLLM·plugin hash, custom operator와 patch 출처
- model·tokenizer digest, quantization recipe, HCCL 환경과 topology

[TileLang의 GPU kernel DSL 검증](/posts/tilelang-gpu-kernel-dsl-validation/)에서 kernel의 빠른 benchmark와 수치 정확성·shape coverage를 분리했듯, 새 Ascend operator도 단일 shape 성능만으로 승격하지 않는다. 최소·대표·최대 batch와 sequence, 비정렬 크기, empty·boundary input, 여러 dtype에서 reference implementation과 비교하고 sanitizer·device error를 확인한다.

## 분산 추론은 card 수가 늘어날수록 정확도와 복구 표면도 넓어진다

단일 NPU 성공은 TP·DP·EP 안정성을 보장하지 않는다. collective, shard, rank memory와 topology가 새 변수가 되며 MoE all-to-all과 long-context KV 분배가 병목이 될 수 있다.

분산 검증은 scale-up 곡선을 단계적으로 만든다.

1. 단일 card에서 정확도·메모리 기준선을 고정한다.
2. 한 node의 2·4·8 card에서 TP별 token diff, collective error, utilization을 비교한다.
3. 여러 node에서는 HCCL topology와 network interface를 고정하고 p50뿐 아니라 p95·p99를 본다.
4. rank process kill, link 저하, device reset과 node 재시작을 주입해 요청 실패와 worker 복구를 관찰한다.
5. model load·warmup·scale-out 시간을 포함해 autoscaling과 rolling update가 가능한지 확인한다.

분산 성능은 tokenizer·HTTP, scheduler queue, host copy, HCCL과 model load를 분리해 trace한다. 한 rank의 memory fragmentation이 전체 collective를 기다리게 할 수 있으므로 rank별 KV cache, communication time과 device health를 같은 request ID에 연결한다.

## CUDA 기준선은 공정한 비교 조건을 먼저 맞춘다

“Ascend가 CUDA보다 빠른가”라는 질문은 모델과 workload가 정의되지 않으면 의미가 없다. 같은 model revision, precision·quantization 목표, max context, scheduler 옵션, input/output token 분포, concurrency, streaming과 SLA를 맞춘다. backend별 최적 설정을 허용하되 어떤 차이를 허용했는지 기록해야 한다.

성능은 최소 네 층으로 측정한다.

- **offline kernel·model**: 고정 batch의 prefill·decode throughput, compile·warmup
- **server microbenchmark**: TTFT, inter-token latency, tokens/s, request latency
- **load test**: 실제 arrival pattern에서 p50·p95·p99, timeout, queue와 goodput
- **운영 비용**: card 수, 전력, host CPU·memory, 유휴율, 배포·장애 대응 시간

평균 tokens/s가 높아도 TTFT p99가 SLA를 넘거나 오류 재시도가 goodput을 낮추면 승격하지 않는다. [NVIDIA Model Optimizer의 양자화 pipeline](/posts/nvidia-modelopt-llm-quantization-pipeline/)처럼 low-precision 경로도 실제 kernel, 품질, KV cache와 batch 효율을 함께 측정한다.

CUDA는 비교점이지 절대 정답이 아니다. 두 backend가 공통 reference와 task metric을 통과해야 하며 CUDA의 기존 bug를 모방하는 것이 목표가 되어서는 안 된다.

## 배포 승격은 정확도 이후에 성능, 마지막에 비용을 본다

<img src="https://heracles-jo.github.io/assets/img/posts/vllm-ascend-llm-serving-validation/validation-matrix.svg" alt="vLLM Ascend 모델 정확도 단일 NPU 분산 성능 장애 복구와 비용 승격 매트릭스" width="1200" height="760" loading="lazy">
_로드 성공에서 바로 비용 비교로 가지 말고, operator 정확도와 분산 안정성을 통과한 조합만 성능 후보로 올린다._

| 게이트 | 최소 증거 | 중단 조건 |
|---|---|---|
| 버전 계약 | 공식 matrix, image·driver·CANN·plugin digest | 재현 가능한 조합을 문서화할 수 없음 |
| 모델 정확도 | token·logprob diff, task metric, 긴 context·제품 fixture | load는 되지만 핵심 workload 품질이 기준 밖 |
| operator | shape·dtype coverage, fallback 탐지, reference 비교 | unsupported path가 조용히 느리거나 다른 precision으로 실행 |
| 단일 NPU | TTFT·ITL·memory·OOM·soak | 짧은 benchmark 뒤 누수·fragmentation·device error 발생 |
| 분산 | TP/DP/EP scaling, HCCL trace, rank fault | card 증가 시 goodput이 줄거나 장애가 전체 cluster hang으로 확산 |
| 운영 | rolling update, canary, metrics, rollback | 새 CANN·plugin 배포 뒤 model별 선택 rollback 불가 |
| 경제성 | SLA 내 goodput/card, 전력, 운영 인력 | peak throughput은 높지만 비용·복구 시간이 기준선보다 악화 |

[LMCache의 KV cache 서빙](/posts/github-trending-lmcache-kv-cache-llm-serving/)에서 cache hit 자체보다 전송·일관성·실패 시 latency를 함께 봐야 했듯, vLLM Ascend의 prefix cache와 KV 최적화도 hit ratio만으로 평가하지 않는다. cache dtype과 backend, 분산 위치, invalidation, model revision 변경 뒤 안전한 폐기를 검증한다.

## migration rehearsal은 shadow traffic에서 rollback까지 이어져야 한다

CUDA service에서 Ascend로 옮길 때 offline benchmark만 통과시키면 production request의 길이 분포, stop 조건, streaming 취소, tool schema와 burst arrival을 놓친다. 먼저 개인정보를 제거한 request corpus를 두 backend에 재생해 입력 token, sampling parameter와 response metadata를 고정한다. non-deterministic sampling은 문자열 일치 대신 task metric, format validity, refusal·tool selection 같은 제품 계약으로 비교하고, greedy fixture는 token·logprob 차이의 시작 위치를 남긴다.

다음 단계의 shadow traffic은 Ascend 응답을 사용자에게 보내지 않되 실제 scheduler와 autoscaling 경로를 통과시킨다. 이때 요청별로 queue time, TTFT, ITL, output tokens, peak KV cache, fallback operator, rank별 HCCL 시간을 같은 correlation ID에 연결한다. CUDA와 Ascend의 timeout 정책이나 max token 기본값이 다르면 backend 성능이 아니라 설정 차이를 측정하게 되므로 manifest에서 명시적으로 맞춘다.

canary는 모델 전체가 아니라 `model revision × quantization × context tier` 단위로 나눈다. 짧은 chat 요청이 안정적이어도 긴 context나 특정 LoRA만 OOM을 만들 수 있기 때문이다. canary 중에는 다음 실패를 의도적으로 주입한다.

- 한 rank를 종료해 inflight 요청이 timeout 안에 실패하고 worker가 격리되는지 본다.
- HCCL link 지연과 packet loss 조건에서 queue가 무한 증가하지 않는지 확인한다.
- device memory 압박을 만들어 새 요청 admission, KV eviction과 OOM 복구를 관찰한다.
- CANN·plugin version이 다른 node가 합류할 때 scheduler가 혼합 cluster를 거부하는지 시험한다.
- streaming client 취소 뒤 decode와 KV block이 실제로 회수되는지 측정한다.

rollback 기준은 평균 latency가 아니라 사용자 영향으로 정한다. 품질 fixture 이탈, p99 TTFT, timeout·5xx, device reset, goodput/card와 전력당 goodput에 각각 상한을 두고 하나라도 넘으면 해당 model route만 CUDA 또는 이전 Ascend image로 되돌린다. rollback 뒤에는 traffic 전환만 확인하지 말고 남은 worker, KV cache, HCCL communicator가 정리됐는지 점검한다. 반쯤 살아 있는 rank가 다음 배포의 hang 원인이 될 수 있다.

승인 자료에는 benchmark 명령보다 재현 가능한 **measurement contract**가 중요하다. corpus revision, arrival distribution, warmup·측정 구간, tokenizer와 prompt template, 성공 요청 정의, percentile 계산법, 제외한 오류를 기록한다. peak tokens/s만 제시하고 timeout을 분모에서 빼거나 compile 시간을 제외했다면 운영 비교가 아니다. 동일 계약으로 새 CANN·driver·plugin을 재측정할 수 있어야 성능 향상과 측정 변경을 구분할 수 있다.

vLLM Ascend는 Ascend fleet이나 공급망 다변화가 필요하고 backend별 validation을 감당할 팀에 맞는다. 소규모 서비스에서 관측·검증 인력이 없고 관리형 API가 SLA를 만족한다면 이식 자체가 과투자일 수 있다.

도입 판단은 세 질문으로 정리된다. **모델·operator·CANN·plugin 조합의 정확도를 CUDA와 공통 reference에 대해 증명했는가, 단일 NPU와 TP·DP·EP에서 tail latency와 장애 복구를 설명할 수 있는가, version manifest와 canary·rollback으로 backend 회귀를 모델별로 차단할 수 있는가.** 이 조건을 통과할 때 vLLM Ascend는 API가 같은 실험 환경을 넘어 CUDA 밖의 운영 가능한 LLM 서빙 선택지가 된다.

## 1차 자료와 확인 범위

- [vLLM Ascend 저장소와 README](https://github.com/vllm-project/vllm-ascend)
- [vLLM Ascend 공식 문서](https://vllm-ascend.readthedocs.io/)
- [설치와 버전 호환성](https://docs.vllm.ai/projects/ascend/en/latest/getting_started/installation.html)
- [지원 기능과 모델](https://docs.vllm.ai/projects/ascend/en/latest/user_guide/support_matrix/index.html)
- [성능 벤치마크 문서](https://docs.vllm.ai/projects/ascend/en/latest/developer_guide/performance_and_debug/performance_benchmark.html)
- [vLLM Ascend 릴리스](https://github.com/vllm-project/vllm-ascend/releases)
- [최근 커밋](https://github.com/vllm-project/vllm-ascend/commits/main/)

저장소 stars·forks·릴리스·활동 수치는 2026년 12월 19일 KST 검증 시점의 공개 스냅샷이며, 2026년 12월 4일의 Trending 순위나 역사적 수치를 정확히 재현한다고 주장하지 않는다.
