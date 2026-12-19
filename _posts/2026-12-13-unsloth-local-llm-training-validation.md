---
title: "Unsloth 로컬 LLM 학습: 메모리 절감보다 먼저 검증할 정확도·내보내기"
description: "Unsloth 로컬 미세조정에서 데이터 포맷, 의미 동등성, 체크포인트 재개, GGUF·런타임 내보내기와 품질 회귀를 검증하는 기준을 정리한다."
author: heracles-jo
date: 2026-12-13 08:10:00 +0900
categories: [AI Infrastructure, Developer Tools]
tags: [unsloth, llm-training, fine-tuning, memory-optimization, model-export]
image:
  path: https://heracles-jo.github.io/assets/img/posts/unsloth-local-llm-training-validation/cover.svg
  alt: "Unsloth 로컬 LLM 학습에서 데이터 계약, 체크포인트, 의미 동등성, GGUF 내보내기를 검증하는 구조"
---

로컬 GPU에서 LLM을 미세조정할 때 가장 눈에 띄는 숫자는 VRAM이다. 같은 모델과 배치를 더 작은 메모리에서 돌릴 수 있다면 실험 횟수가 늘고 장비 선택 폭도 커진다. 그러나 메모리 사용량이 줄었다는 사실은 학습 결과가 같다는 뜻이 아니다. chat template 하나가 달라져도 loss가 내려가는 동안 실제 대화 품질은 무너질 수 있고, 노트북 안에서는 정상인 adapter가 GGUF 변환 뒤 반복 출력을 만들 수도 있다.

[unslothai/unsloth](https://github.com/unslothai/unsloth)는 LoRA·QLoRA·full fine-tuning과 여러 모델·하드웨어 경로를 빠르고 적은 메모리로 실행하는 도구다. 공식 문서는 데이터 형식, checkpoint 재개, merged model과 GGUF 저장 경로를 제공한다. 이 편의성의 가치는 크지만, 검증 단위는 “학습 셀이 끝났다”가 아니라 **동일한 학습 의미가 데이터 준비부터 대상 런타임까지 유지됐는가**여야 한다.

2026년 12월 19일 KST 공개 상태를 확인했을 때 저장소는 약 8.4만 stars, Apache-2.0 라이선스였고, 12월 18일 `v0.1.937-beta` 릴리스까지 빠르게 변경되고 있었다. 저장소 README는 2배 빠른 학습과 70% 적은 VRAM, 정확도 손실 없음을 제품 방향으로 제시한다. 이 글은 그 수치를 일반 법칙으로 받아들이지 않는다. 모델·GPU·sequence length·attention 구현·precision이 고정된 실험에서만 기준 구현과 비교할 수 있는 **시점별 upstream 주장**으로 다룬다.

## 첫 오류는 커널보다 데이터 포맷에서 시작한다

Unsloth 문서는 continued pretraining용 raw corpus, 단일 지시용 instruct 형식, ShareGPT의 `from`/`value`, ChatML의 `role`/`content`를 구분한다. 결국 trainer가 소비하는 것은 문자열이나 token sequence지만, 그 앞의 변환이 supervision의 의미를 결정한다. `user`와 `assistant`를 뒤바꾸거나, 마지막 EOS를 빠뜨리거나, system prompt를 매 샘플 중복 삽입하면 코드가 실패하지 않은 채 잘못된 목표를 학습한다.

![Unsloth 데이터가 학습 가능한 토큰과 loss mask로 변환되는 계약](https://heracles-jo.github.io/assets/img/posts/unsloth-local-llm-training-validation/data-contract.svg)
_그림 1. 원본 JSON이 유효하다는 것과 모델이 의도한 역할·경계·정답 토큰을 학습한다는 것은 다른 검증이다._

학습 전에 최소 100개 샘플을 token 수준으로 펼쳐 봐야 한다. 원문 대화, template 적용 문자열, token ID, attention mask, label mask를 한 행으로 저장하고 다음을 확인한다.

- 역할 순서가 `system → user → assistant` 계약과 일치하는가
- assistant 답변만 학습하려는 경우 prompt token이 실제로 masking됐는가
- EOS·turn delimiter가 한 번만 들어가며 추론 템플릿과 같은가
- truncation이 정답 끝부분이나 tool-call JSON을 체계적으로 잘라내지 않는가
- packing 뒤 서로 다른 샘플의 경계와 position 처리가 의도와 같은가
- 빈 답변, 다중 system message, 비정상 Unicode, 긴 코드 블록이 조용히 통과하지 않는가

이 검사는 [MiniMind 학습 재현성 글](/posts/minimind-small-llm-training-reproducibility/)의 데이터 manifest보다 한 단계 더 내려간다. 파일 hash가 같아도 tokenizer revision과 template 함수가 바뀌면 실제 학습 token은 달라진다. 따라서 dataset hash와 함께 **rendered text hash, tokenizer 파일 hash, template 이름·내용, masking 정책**을 기록해야 한다.

## 빠른 구현의 정확도는 loss 하나로 증명되지 않는다

“정확도 손실 없음”을 검증하려면 Unsloth run과 비교 기준 run의 의미를 맞춰야 한다. base model revision, adapter target module, LoRA rank·alpha·dropout, optimizer, scheduler, seed, effective batch size, sequence length, packing, gradient checkpointing, precision을 고정한다. GPU 메모리에 맞추려고 batch와 accumulation을 바꿨다면 optimizer step 수와 token 수를 다시 맞춘다.

두 실행의 bitwise 동일성은 현실적인 목표가 아닐 수 있다. fused kernel, BF16 연산 순서, dropout, 데이터 loader가 작은 수치 차이를 만든다. 대신 다음 세 층의 동등성을 본다.

1. **구조 동등성**: trainable parameter 이름·수, adapter 삽입 위치, tokenizer와 special token이 같다.
2. **학습 동등성**: 고정된 작은 batch에서 초기 loss, gradient norm, 몇 step 뒤 weight delta 분포가 허용 범위 안에 있다.
3. **행동 동등성**: holdout prompt에서 형식 준수, 정답률, 거부·반복·길이 분포가 기준 run과 통계적으로 비슷하다.

최고 점수만 고르면 회귀가 숨는다. 학습 데이터와 닮은 prompt, 낯선 표현, 긴 문맥, 한국어·영어 혼합, 빈 system prompt, tool schema 오류를 층화하고 paired 결과를 저장한다. 품질 지표는 task accuracy뿐 아니라 exact format, JSON parse rate, EOS 도달률, 반복 n-gram, hallucination 유형을 포함한다. [Marin 오픈 모델 학습 재현성](/posts/marin-open-model-training-reproducibility/)에서 artifact DAG를 강조한 이유도 같다. 빠른 학습 엔진은 실험 계보를 대신하지 않는다.

실험 계약은 실행 전에 작성해야 한다. 기준 run과 Unsloth run에 같은 prompt ID를 부여하고, 허용할 task별 회귀 폭과 peak VRAM·wall time 개선의 최소치를 함께 고정한다. 예를 들어 전체 평균은 같아도 긴 한국어 답변에서만 EOS 실패가 늘면 승인하지 않는다. 반대로 loss의 미세한 차이만으로 실패시키지 않고, bootstrap 신뢰구간이나 반복 seed 분산 안에서 행동 지표가 동등한지 판단한다. run manifest에는 GPU 모델, driver·CUDA, PyTorch와 Unsloth commit, kernel 선택, 실제 처리 token 수를 남긴다. 이 계약이 있어야 빠른 설정을 보고 사후에 성공 기준을 낮추는 선택 편향을 막을 수 있다.

## checkpoint 재개는 같은 폴더에서 시작하는 기능이 아니다

공식 checkpoint 문서는 `save_strategy`, `save_steps`를 설정하고 `trainer.train(resume_from_checkpoint=True)`로 최신 checkpoint를 재개하는 경로를 설명한다. 하지만 파일이 로드됐다는 로그만으로 연속성이 증명되지는 않는다. model·adapter뿐 아니라 optimizer, scheduler, gradient scaler, global step, RNG, sampler 위치가 복원돼야 한다.

검증은 300 step 같은 짧은 고정 실험으로 충분히 시작할 수 있다.

- A: 중단 없이 300 step 실행
- B: 137 step에서 정상 종료 후 같은 환경으로 재개
- C: 137 step에서 process kill 후 마지막 durable checkpoint로 재개

A·B·C의 실제 처리 sample ID, learning-rate sequence, optimizer step, loss와 최종 평가를 비교한다. checkpoint 간격 때문에 C가 일부 batch를 재처리하는 것은 허용할 수 있지만, 그 범위가 기록돼야 한다. 데이터 순서가 달라졌거나 scheduler가 처음부터 시작했다면 “resume 성공”이 아니다. dependency를 최신으로 올린 뒤 과거 checkpoint를 여는 경로도 별도 시험한다. 빠르게 배포되는 beta 릴리스에서는 checkpoint와 코드 revision을 묶지 않으면 복구가 업그레이드 실험으로 변한다.

복구 시험은 정상 종료만 다루지 않는다. checkpoint 파일 기록 중 디스크 부족, adapter만 있고 optimizer state가 없는 부분 복사, object storage 업로드 지연도 주입한다. loader는 불완전한 최신 디렉터리를 건너뛰거나 명확히 실패해야 하며, 조용히 초기 학습으로 돌아가서는 안 된다. 재개 직후 첫 batch ID와 LR을 별도 로그로 남기면 “파일을 읽었다”와 “끊긴 지점에서 이어졌다”를 구분할 수 있다.

## GGUF 생성 성공과 런타임 의미 보존을 분리한다

Unsloth 공식 문서는 `save_pretrained_gguf`로 `q4_k_m`, `q8_0`, `f16` 등을 저장하고, merged 16-bit 모델을 만든 뒤 수동 변환하는 경로도 안내한다. 같은 문서는 Unsloth 안에서는 잘 동작하지만 Ollama·llama.cpp·vLLM 같은 외부 런타임에서 출력이 나빠질 때 잘못된 chat template와 EOS token을 우선 확인하라고 경고한다. 이것이 내보내기 검증의 핵심이다.

![학습 checkpoint에서 merged model, GGUF, 대상 런타임으로 갈 때 필요한 의미 동등성 게이트](https://heracles-jo.github.io/assets/img/posts/unsloth-local-llm-training-validation/export-gates.svg)
_그림 2. 파일 변환은 배포 준비의 중간 단계다. 같은 prompt bytes와 generation 조건에서 행동을 비교해야 내보내기가 끝난다._

내보내기마다 네 개의 기준점을 보존한다.

| 단계 | 보존할 artifact | 비교할 결과 |
|---|---|---|
| adapter inference | base revision, adapter config·weights | 학습 직후 기준 logits·생성 |
| merged FP16/BF16 | merged weight hash, tokenizer, config | adapter 경로와 logits·생성 차이 |
| GGUF·양자화 | converter revision, quantization, metadata | merged 모델 대비 task·형식 회귀 |
| 대상 runtime | runtime version, template, stop token, sampling | 실제 API 요청의 출력·latency·memory |

고정 prompt 50~200개에 대해 greedy generation을 먼저 비교하면 sampling 노이즈를 줄일 수 있다. 가능하면 첫 N token의 logits 또는 top-k 순위를 비교하고, 불가능하면 생성 문자열·stop 위치·반복률을 본다. 이후 실제 temperature와 tool-call 설정을 적용한다. [NVIDIA Model Optimizer 양자화 파이프라인](/posts/nvidia-modelopt-llm-quantization-pipeline/)처럼 양자화는 파일 크기 작업이 아니라 품질 예산을 소비하는 배포 변경이다.

GGUF의 모델 metadata에 template가 들어 있어도 호출자가 다른 template를 덧씌울 수 있다. tokenizer vocabulary와 added token, BOS/EOS ID, rope 설정, context length도 함께 대조한다. 결과가 나빠졌을 때 양자화 탓으로 결론 내리기 전에 merged FP16부터 단계별로 이분 탐색해야 한다. adapter merge에서 이미 달라졌다면 GGUF codec을 바꿔도 해결되지 않는다.

## 메모리 최적화는 end-to-end 비용표로 평가한다

peak VRAM만 측정하면 CPU RAM, offload, 저장 공간, 변환 시간과 재시도 비용이 빠진다. [AirLLM 저VRAM 계층 스트리밍](/posts/airllm-low-vram-layer-streaming/)에서 실행 가능성과 실용적인 처리량을 구분했듯, Unsloth도 OOM을 피한 뒤 tokens/sec와 품질·운영 시간을 같이 봐야 한다. [KTransformers 이기종 추론](/posts/github-trending-ktransformers-heterogeneous-llm-inference/)과 연결할 때는 학습 최적화와 배포 런타임 최적화를 같은 숫자로 섞지 않는다.

PoC 표에는 다음이 필요하다.

| 검증 축 | 최소 지표 | 중단 조건 |
|---|---|---|
| 데이터 의미 | template fixture, label coverage, truncation·packing 통계 | 정답 token이 masking되거나 역할 경계가 달라짐 |
| 기준 동등성 | loss·gradient·weight delta, paired holdout | 메모리는 줄지만 특정 task·언어가 일관되게 회귀 |
| 복구 | sample 순서, LR, optimizer·RNG, 재처리 범위 | 재개 뒤 step만 맞고 학습 궤적이 끊김 |
| 내보내기 | adapter→merge→GGUF→runtime 단계별 비교 | 변환 성공 후 반복·무한 생성·형식 오류 증가 |
| 자원 | peak VRAM·RAM, tokens/sec, wall time, export disk | VRAM 절감이 CPU 병목·변환 시간으로 이동 |
| 재현성 | code·model·data·tokenizer·converter hash | 다음 주 같은 artifact를 다시 만들 수 없음 |

Unsloth를 선택할 이유는 분명하다. 제한된 하드웨어에서 더 많은 모델과 설정을 시험하고, 학습에서 로컬 배포까지 한 흐름으로 연결할 수 있다. 다만 속도와 메모리 개선은 검증을 줄여 주지 않는다. 오히려 실험이 빨라질수록 잘못된 template와 불완전한 export가 더 빠르게 양산될 수 있다.

도입 판단은 세 문장으로 정리된다. **학습 입력의 역할·mask·EOS를 token 수준에서 증명했는가. 기준 구현과 checkpoint 재개가 허용 가능한 품질 범위 안에서 같은 의미를 유지하는가. merged model과 GGUF가 실제 대상 런타임에서도 같은 대화 계약을 지키는가.** 이 세 질문에 artifact와 paired evaluation으로 답할 수 있을 때 메모리 절감은 성능 홍보가 아니라 반복 가능한 로컬 LLM 개발 능력이 된다.

## 1차 자료와 확인 범위

- [Unsloth 공식 저장소와 README](https://github.com/unslothai/unsloth)
- [공식 Datasets Guide](https://docs.unsloth.ai/basics/datasets-guide), [Chat Templates](https://docs.unsloth.ai/basics/chat-templates)
- [Finetuning from Last Checkpoint](https://docs.unsloth.ai/basics/finetuning-from-last-checkpoint)
- [Saving to GGUF](https://docs.unsloth.ai/basics/inference-and-deployment/saving-to-gguf)
- [공식 releases](https://github.com/unslothai/unsloth/releases)

저장소 수치와 최신 릴리스 표기는 2026년 12월 19일 KST 공개 GitHub API·공식 문서 확인 시점의 스냅샷이다. 모델 지원, 저장 API와 런타임 호환성은 빠르게 바뀌므로 실제 실험에서는 고정한 commit과 문서 revision을 다시 확인해야 한다.
