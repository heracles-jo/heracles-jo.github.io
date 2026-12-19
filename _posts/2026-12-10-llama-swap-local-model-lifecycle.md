---
title: "llama-swap 로컬 모델 수명주기: VRAM 회수·라우팅·콜드 스타트 운영"
description: "llama-swap의 TTL unload, group·matrix·capacity 라우팅과 동시성 제어를 분석하고 VRAM 회수와 콜드 스타트 사이의 운영 SLO를 설계한다."
author: heracles-jo
date: 2026-12-10 08:30:00 +0900
categories: [AI Infrastructure, Self Hosting]
tags: [llama-swap, local-llm, model-routing, vram-management, inference-server]
image:
  path: https://heracles-jo.github.io/assets/img/posts/llama-swap-local-model-lifecycle/cover.svg
  alt: "llama-swap이 로컬 LLM 요청에 따라 모델을 로드 라우팅 유휴 해제하고 VRAM을 회수하는 수명주기"
---

로컬 GPU 한 장에 여러 모델을 올리는 문제는 “모델 파일이 몇 GB인가”만으로 풀리지 않는다. 같은 VRAM을 코드 모델, 대화 모델, embedding, reranker, 음성 모델이 시간대별로 나눠 쓰면 로드·대기·추론·유휴·종료가 하나의 수명주기가 된다. VRAM을 빨리 비우면 다음 요청의 콜드 스타트가 길어지고, 모델을 오래 유지하면 다른 모델 요청이 queue에서 기다린다. 이때 필요한 것은 단순한 reverse proxy가 아니라 **어떤 모델을 언제 살리고, 무엇과 공존시키며, 언제 확실히 죽였다고 판정할지**를 정하는 제어면이다.

[mostlygeek/llama-swap](https://github.com/mostlygeek/llama-swap)은 OpenAI·Anthropic 호환 요청에서 model ID를 읽어 대응하는 로컬 inference server를 시작하고, 필요하면 기존 server를 교체하는 Go 기반 도구다. llama.cpp 계열뿐 아니라 vLLM, stable-diffusion.cpp, audio.cpp, ComfyUI 등 command로 실행 가능한 upstream을 다룬다. 2026년 12월 19일 KST 공개 GitHub API 스냅샷은 6,535 stars, 603 forks, MIT 라이선스, 12월 19일 KST의 최근 push를 표시했다. 이 값은 검증 시점의 현재 상태이며 12월 10일의 과거 Trending 순위를 재구성한 숫자가 아니다.

## 핵심 자원은 VRAM이 아니라 전환 시간까지 포함한 용량이다

모델 A가 10GB, B가 8GB이고 GPU가 16GB라면 둘을 동시에 못 올린다는 계산은 쉽다. 운영에서 더 어려운 값은 A를 내리는 시간, VRAM이 실제 반환될 때까지의 지연, B weight를 disk에서 읽고 backend health check가 통과하는 시간, 첫 token이 나오기까지의 warmup이다. 사용자가 체감하는 latency는 다음과 같이 분해해야 한다.

`요청 대기 + 기존 모델 drain + 종료 + VRAM 회수 + 새 프로세스 시작 + weight load + health readiness + inference`

![llama-swap 로컬 모델 요청이 라우터 큐 로드 readiness 추론 TTL unload를 지나는 수명주기](https://heracles-jo.github.io/assets/img/posts/llama-swap-local-model-lifecycle/model-lifecycle.svg)
_그림 1. “프로세스 시작”과 “첫 요청을 받을 준비 완료”를 분리하고, unload 뒤 GPU 메모리가 실제로 반환됐는지까지 수명주기에 포함한다._

[AirLLM 저VRAM 레이어 스트리밍 분석](/posts/airllm-low-vram-layer-streaming/)에서 VRAM에 들어간다는 사실과 실용적인 처리량을 구분했듯, llama-swap도 여러 모델을 등록할 수 있다는 사실과 예측 가능한 SLO로 전환할 수 있다는 사실이 다르다. 모델별로 최소 다섯 값을 측정해야 한다.

- idle 상태에서 process·VRAM이 완전히 해제되는 시간
- cold start의 p50·p95·p99와 첫 token 시간
- warm request의 queue·first-token·tokens/sec
- 동시 요청이 있을 때 drain과 swap 대기 시간
- 실패한 start·health check·stop 뒤 남는 process와 VRAM

이 값이 없으면 TTL과 eviction cost는 정책이 아니라 감에 의존한 숫자가 된다.

## TTL은 모델 수명이 아니라 마지막 활동 이후의 유휴 시간이다

공식 TTL 문서는 기본적으로 모델이 다른 GPU 수요에 의해 교체될 때까지 loaded 상태로 남고, `ttl`을 설정하면 일정 시간의 inactivity 뒤 unload한다고 설명한다. `globalTTL: 0`은 자동 unload를 하지 않으며, model의 `ttl: -1`은 전역 값을 상속하고, `0`은 자동 해제를 끄며, 양수는 초 단위 idle timeout이다. 타이머는 모델이 태어난 시점이 아니라 요청마다 재설정되는 유휴 시간이다.

이 구분은 traffic이 드문 모델에서 중요하다. 5분마다 한 번 호출되는 모델에 TTL 60초를 주면 요청마다 큰 cold start 비용을 낸다. 반대로 하루 한 번 쓰는 30GB 모델을 영구 상주시킬 이유도 약하다. 처음부터 하나의 전역 TTL을 모든 모델에 적용하지 말고 모델을 세 부류로 나누는 편이 낫다.

1. **상주 utility**: embedding·reranker처럼 자주 쓰고 작은 모델. `ttl: 0` 또는 persistent group.
2. **interactive**: 대화·코딩처럼 first-token SLO가 중요한 모델. 긴 TTL과 높은 eviction cost.
3. **batch·희소 모델**: 이미지·음성·실험 모델. 짧은 TTL을 허용하되 client timeout을 cold start에 맞춘다.

`unloadTimeout`은 TTL과 다른 값이다. TTL이 unload 시작 시점을 정한다면 unloadTimeout은 종료를 얼마나 기다릴지 정한다. Docker에서 `cmdStop` 없이 local `docker run` client만 종료하면 container가 남아 VRAM을 계속 잡을 수 있다. 공식 문서는 `cmdStop: docker stop ${MODEL_ID}`와 충분한 `unloadTimeout`을 함께 쓰라고 명시한다. timeout이 너무 짧으면 graceful shutdown 도중 force kill되어 child process나 container가 남을 수 있다.

ComfyUI처럼 websocket을 쓰는 경로도 함정이다. 특정 호환 설정에서 websocket traffic이 activity로 계산되지 않으면 긴 render를 지켜보는 동안 idle로 판단해 unload할 수 있다. TTL은 모든 backend에 같은 “요청” 의미를 갖지 않는다. HTTP, SSE, websocket, background job별로 activity 판정이 실제 workload와 맞는지 검증해야 한다.

## group은 이해하기 쉽고 matrix는 전환 비용을 표현한다

llama-swap의 기본은 한 번에 하나의 모델이다. 여러 모델을 함께 운영하려면 `routing.router.use`에서 group, matrix, capacity 중 하나를 선택한다. group은 멤버 간 swap, 다른 group에 대한 exclusive, 다른 요청으로도 제거되지 않는 persistent를 조합한다. 큰 LLM들은 `swap: true`, embedding·reranker는 `swap: false`인 non-exclusive group으로 두는 구성이 읽기 쉽다.

matrix는 허용되는 모델 조합을 식으로 선언한다. `(coder | chat) & embedding`은 coder 또는 chat 중 하나와 embedding의 공존을 허용한다. 요청 모델이 아직 없으면 후보 set을 계산하고, 현재 실행 중이지만 후보에 없는 모델의 `evict_costs` 합이 낮은 조합을 고른다. 요청 처리 중인 모델을 가능한 유지하고, 불가피하면 새 요청을 queue에 둔 뒤 기존 요청이 끝나기를 기다린다. 느린 vLLM backend나 큰 weight에는 높은 eviction cost를 줘 불필요한 교체를 줄일 수 있다.

capacity router는 조합을 일일이 나열하지 않고 `ram`, `gpu0` 같은 pool과 모델별 소비량을 선언한다. 다만 llama-swap이 실제 VRAM을 측정해 배치하는 것은 아니다. 문서상 pool 이름과 단위는 사용자가 정의하며, GPU 배치는 각 model command가 책임진다. context size, KV cache, backend overhead를 빼먹으면 설정상 fit이 실제 OOM을 만든다. 특히 config reload 때 새 router가 만들어지고 이전 process가 정리되기 전 잠시 겹칠 수 있으므로 물리 한계에 딱 맞춘 계산은 위험하다.

[OMLX Apple Silicon LLM 서버 분석](/posts/github-trending-omlx-apple-silicon-llm-server/)에서 continuous batching과 RAM·SSD 계층을 함께 봤듯, llama-swap의 라우팅도 모델 weight만 세어서는 안 된다. KV cache와 동시 context, Metal/CUDA allocator의 잔류, 다른 desktop workload를 포함한 headroom이 필요하다.

## concurrency와 queue는 같은 제어가 아니다

공식 capacity·queue 문서에 따르면 router는 model swap을 직렬화하고 선택한 model이 준비될 때까지 요청을 queue한다. `models.*.concurrencyLimit`은 한 model의 active parallel request를 제한한다. `globalConcurrencyLimit`은 모든 model을 합친 동시 inference 요청 수를 제한하며, 한도에 도달하면 기다리게 하지 않고 HTTP 429를 즉시 반환한다. websocket session도 열린 동안 하나의 요청으로 계산된다.

이 차이를 모르면 client retry가 문제를 증폭한다. 모델이 loading 중이라 queue가 길어진 상황에서 여러 client가 짧은 timeout과 즉시 retry를 쓰면 같은 작업이 중복으로 쌓인다. 반대로 global limit의 429를 영구 실패로 처리하면 일시적인 보호 장치가 사용자 오류가 된다. client에는 상태별 정책이 필요하다.

| 상태 | 서버 의미 | client 권장 동작 |
|---|---|---|
| loading·swap queue | 준비될 때까지 대기 | cold-start budget을 포함한 긴 timeout, 취소 전파 |
| 429 concurrency limit | 현재 동시 처리 한도 | jitter를 둔 bounded retry, retry budget 제한 |
| 503 pause | 운영자가 inference 중단 | 자동 반복보다 명시적 unavailable 처리 |
| start/health 실패 | backend 준비 실패 | 제한된 재시도 후 circuit open, 운영 알림 |

FIFO scheduler에는 model별 priority를 줄 수 있다. interactive model을 batch보다 높게 둘 수 있지만, 우선순위만으로 starvation이 사라지지는 않는다. 고우선 요청이 계속 들어오면 batch가 끝없이 밀릴 수 있으므로 최대 대기 시간과 별도 시간창을 둬야 한다.

## health check는 프로세스 생존이 아니라 실제 추론 준비를 증명해야 한다

모델 서버가 port를 열었다고 weight load와 GPU kernel 준비가 끝난 것은 아니다. readiness가 너무 이르면 첫 사용자 요청이 warmup 실패를 떠안는다. 너무 늦으면 실제로 준비된 backend를 router가 계속 unavailable로 본다. 최소한 health gate는 process alive, HTTP endpoint, model ID 확인, 짧은 inference probe를 단계적으로 구분한다.

[저장된 KV cache를 재사용하는 LMCache 분석](/posts/github-trending-lmcache-kv-cache-llm-serving/)처럼 cache가 있는 시스템에서는 cold start 정의도 세분화해야 한다. process cold, model weight warm, filesystem page cache warm, prefix/KV warm 상태는 서로 다른 latency를 만든다. 벤치마크는 각 상태를 일부러 만들어 측정해야 한다.

![llama-swap의 VRAM 회수 라우팅 동시성 health와 cold-start SLO를 검증하는 운영 게이트](https://heracles-jo.github.io/assets/img/posts/llama-swap-local-model-lifecycle/slo-gates.svg)
_그림 2. 모델이 “실행 중”이라는 상태를 readiness, 실제 추론 성공, VRAM 반환과 분리해 측정한다._

실패 주입도 필요하다. 잘못된 model path, 손상된 weight, port 충돌, OOM, health timeout, SIGTERM 무시, container daemon 중단을 각각 재현한다. 실패 후 queue가 풀리는지, 다른 model이 선택되는지, orphan process가 남는지, `/running`과 실제 GPU process가 일치하는지 확인한다.

## 운영 SLO는 warm과 cold를 섞지 않는다

하나의 p95 latency에 warm·cold request를 섞으면 둘 다 설명하지 못한다. 다음처럼 별도 SLO를 두는 편이 유용하다.

- warm interactive: queue p95 200ms 이하, first token p95 2초 이하
- cold interactive: load 시작부터 readiness p95 25초 이하, 성공률 99% 이상
- swap: in-flight 요청 강제 종료 0건, 최대 drain 60초
- reclamation: unload 완료 후 10초 안에 목표 VRAM의 95% 이상 반환
- queue: model별 최대 대기와 취소된 요청 잔류 0건
- lifecycle: 24시간 반복 swap에서 orphan process·port·VRAM leak 0건

수치는 hardware와 model에 맞춰 정해야 하지만 분류는 유지해야 한다. [KTransformers 이기종 LLM 추론 분석](/posts/github-trending-ktransformers-heterogeneous-llm-inference/)과 [Modular MAX 이기종 추론 분석](/posts/modular-max-hardware-portable-ai-inference/)에서 hardware portability를 실제 latency와 operator 지원으로 검증했듯, llama-swap도 여러 backend를 실행할 수 있다는 호환성보다 종료 신호·health·streaming·metric 계약이 일관적인지를 봐야 한다.

도입 판단은 세 질문으로 정리된다. **TTL이 실제 사용 패턴과 cold-start 비용을 반영하는가, group·matrix·capacity 규칙이 물리 자원과 in-flight 요청을 안전하게 보존하는가, 프로세스 종료가 아니라 VRAM 반환과 다음 모델 readiness까지 관측되는가.** 이 세 조건을 반복 시험으로 증명하면 llama-swap은 편리한 모델 스위처를 넘어 단일 로컬 GPU를 예측 가능한 서비스 자원으로 운영하는 수명주기 관리 계층이 된다.

## 1차 자료와 확인 범위

- [llama-swap 공식 저장소와 README](https://github.com/mostlygeek/llama-swap)
- [TTL과 자동 unload 공식 가이드](https://github.com/mostlygeek/llama-swap/blob/main/docs/kb/guides/model-runtime/ttl-and-unloading.md)
- [group·matrix·capacity 라우팅 공식 가이드](https://github.com/mostlygeek/llama-swap/blob/main/docs/kb/guides/routing/groups-and-matrix.md)
- [capacity와 request queue 공식 가이드](https://github.com/mostlygeek/llama-swap/blob/main/docs/kb/guides/routing/capacity-and-queues.md)
- [공식 configuration example](https://github.com/mostlygeek/llama-swap/blob/main/config.example.yaml)
- [공식 releases](https://github.com/mostlygeek/llama-swap/releases), [MIT LICENSE](https://github.com/mostlygeek/llama-swap/blob/main/LICENSE.md)

저장소와 문서는 2026년 12월 19일 KST에 확인했다. 실제 배포에서는 사용할 llama-swap release와 각 inference backend 버전을 고정하고, GPU driver·model format·종료 신호·health endpoint를 같은 fixture로 다시 검증해야 한다.
