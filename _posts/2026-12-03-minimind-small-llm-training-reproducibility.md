---
title: "MiniMind 소형 LLM 학습: 2시간 재현의 검증 기준"
description: "MiniMind의 사전학습·SFT 파이프라인을 따라 2시간 학습 주장의 조건, 데이터 계보, 체크포인트 복구와 교육용 PoC 검증 기준을 정리한다."
author: heracles-jo
date: 2026-12-03 07:55:00 +0900
categories: [AI Infrastructure, Developer Tools]
tags: [minimind, llm-training, small-language-model, pytorch, reproducibility]
image:
  path: https://heracles-jo.github.io/assets/img/posts/minimind-small-llm-training-reproducibility/cover.svg
  alt: "MiniMind 소형 LLM을 데이터 토크나이저 사전학습 SFT 평가 단계로 재현하는 검증 구조"
---

“2시간 만에 LLM을 처음부터 학습한다”는 문장은 학습을 시작하게 만드는 좋은 표지판이지만, 실험 결과를 설명하는 계약은 아니다. 어떤 단계가 2시간인지, 어느 GPU와 데이터 크기를 썼는지, 사전학습과 지도 미세조정 중 무엇을 포함하는지, 같은 결과를 다른 장비에서 다시 만들 수 있는지를 분리해야 한다. 모델이 문장을 생성했다는 사실과 학습 파이프라인을 이해하고 재현했다는 사실도 다르다.

[jingyaogong/minimind](https://github.com/jingyaogong/minimind)는 약 64M 파라미터의 소형 언어 모델을 네이티브 PyTorch로 구현하고, tokenizer·사전학습·SFT·LoRA·DPO·PPO·GRPO·Agentic RL·증류까지 한 저장소에서 따라가도록 만든 교육형 프로젝트다. 공식 README는 비용 약 3위안과 2시간을 강조하지만, 같은 문서의 주석은 **2시간이 단일 RTX 3090에서 SFT 1 epoch를 실행한 측정값**이라고 범위를 좁힌다. 따라서 이 글의 질문은 “정말 2시간인가”가 아니다. **작은 모델을 통해 데이터에서 평가까지의 연결을 배우되, 마케팅 숫자와 재현 가능한 실험을 어떻게 구분할 것인가**다.

2026년 12월 3일 08시 5분 KST 전후 [GitHub Trending daily](https://github.com/trending?since=daily)에서 MiniMind는 `557 stars today`로 표시됐다. GitHub API 확인 시점에는 74,786 stars, 9,910 forks, Apache-2.0 라이선스, 82개의 열린 issue·PR이 집계됐고, 기본 브랜치의 최신 push는 11월 26일이었다. 최근 변경에는 learning-rate warmup의 step 계산 수정과 CPU·Windows 호환성 보완이 포함됐다. 이 수치와 활동은 시점별 공개 스냅샷이며 학습 품질이나 재현성을 보증하지 않는다. 이번 실행에서는 Search Console·Analytics의 실제 검색어와 유입 데이터에 접근하지 못해 선정 근거로 사용하지 않았다.

## 후보 비교: 포화된 에이전트 도구 사이에서 학습 실습 의도를 분리했다

오늘 daily·weekly 상위 후보 대부분은 이 블로그가 이미 다룬 검색 의도와 가까웠다. 저장소 이름보다 독자가 해결하려는 질문, 1차 자료의 깊이, 장기 검색 가치를 비교했다.

| 후보 | 확인 시점 신호 | 중복·검색 의도·장기 가치 판단 |
|---|---|---|
| [MiniMind](https://github.com/jingyaogong/minimind) | daily 557, API 74,786 stars, Apache-2.0, 최근 학습 loop 수정 | 파운데이션 모델 플랫폼이 아니라 **개인 GPU에서 LLM 전체 학습 단계를 관찰하고 재현하는 실습**으로 의도를 좁힐 수 있어 선택했다. |
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | daily 1,593 | 승인된 레드팀 자동화는 Security Audit Skill·Codex Security 글의 권한과 증거 검증 의도와 직접 경쟁한다. |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | daily 578 | GUI 기능을 agent-native CLI로 노출하는 중심 논지는 기존 에이전트 네이티브 도구 글에서 반복됐다. |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | daily 842 | 웹 수집과 에이전트 지식 인입은 Scrapling·MarkItDown·PDF 파서 클러스터와 검색 의도가 가깝다. |
| [Plannotator](https://github.com/backnotprop/plannotator) | weekly 1,222, API 16,206 stars, Apache-2.0, 당일 릴리스 | 사람의 계획·주석·코드 리뷰 UX는 설계 리뷰와 AI 코드 리뷰 글의 중심 질문에 인접한다. |

기존 [Marin의 오픈 모델 학습 재현성 글](/posts/marin-open-model-training-reproducibility/)은 데이터 큐레이션부터 클러스터 실행, 실패 회고와 artifact DAG까지 조직 규모의 학습 운영을 다뤘다. MiniMind는 그 축소판이 아니다. 목표는 고성능 파운데이션 모델을 만드는 것이 아니라, 학습 코드가 숨겨 버리는 입력·loss·optimizer·checkpoint의 관계를 작은 규모에서 직접 보는 데 있다. 검색 의도도 “학습 플랫폼 도입”보다 “LLM from scratch 실습을 어떻게 검증할까”에 가깝다.

## 전체 파이프라인을 볼 수 있다는 것이 MiniMind의 핵심 가치다

MiniMind의 장점은 모델 크기보다 경계가 한 저장소 안에 드러난다는 점이다. 기본 quick path는 `pretrain_t2t_mini.jsonl`로 사전학습하고, `sft_t2t_mini.jsonl`로 full SFT를 수행한 뒤, 생성 결과와 benchmark를 확인하는 순서다. 별도 스크립트로 tokenizer 학습, LoRA, DPO, PPO·GRPO, 도구 호출, 증류까지 확장할 수 있다.

![MiniMind 소형 LLM 학습에서 데이터부터 평가까지 분리한 아키텍처](https://heracles-jo.github.io/assets/img/posts/minimind-small-llm-training-reproducibility/architecture.svg)
_그림 1. 작은 모델의 장점은 단계가 적다는 데 있지 않고, 각 단계의 입력·출력·실패를 개인이 끝까지 추적할 수 있다는 데 있다._

사전학습 스크립트의 기본 설정은 hidden size 768, 8개 layer, sequence length 340, batch size 32, gradient accumulation 8, AdamW와 gradient clipping 1.0이다. SFT는 같은 기본 모델 크기에서 sequence length 768, batch size 16, learning rate `1e-5`를 사용한다. 두 스크립트 모두 seed, dtype, 데이터 경로, Dense·MoE 선택, checkpoint resume를 명시적으로 받는다. 고수준 trainer가 한 줄로 감추는 선택을 코드에서 따라갈 수 있다는 점이 교육적으로 유용하다.

하지만 “네이티브 PyTorch”가 모든 의존성과 추상화를 없앤다는 뜻은 아니다. 실제 requirements에는 `transformers`, `datasets`, `trl`, ModelScope, SwanLab, FastAPI 등 여러 패키지가 고정돼 있고, Transformers 형식 모델을 불러올 때 inference 코드가 `trust_remote_code=True`를 사용한다. 핵심 알고리즘을 직접 구현한 것과 실행 공급망이 단순한 것은 다른 문제다. 학습 코드를 읽는 실습에서도 Python 환경, PyTorch·CUDA 조합, 데이터 다운로드 경로와 모델 파일의 출처를 기록해야 한다.

## ‘2시간’은 전체 학습 비용이 아니라 특정 SFT 측정값이다

프로젝트 README의 가장 중요한 문장은 큰 제목이 아니라 주석이다. 2시간은 단일 NVIDIA 3090에서 SFT 1 epoch를 돌린 시간이며, 3위안은 그에 대응한 GPU 임대 비용이라고 명시한다. 이 범위에는 적어도 다음 항목이 자동으로 포함되지 않는다.

- 사전학습 데이터와 SFT 데이터의 다운로드·검증 시간
- tokenizer를 새로 학습하거나 데이터 정제·중복 제거를 수행하는 시간
- pretraining부터 SFT까지 모든 단계를 같은 환경에서 재실행하는 시간
- 여러 seed, checkpoint 복구, benchmark와 사람 평가를 반복하는 비용
- 실패한 설치, CUDA 불일치, CPU·MPS fallback과 디스크·네트워크 비용
- 공개 checkpoint를 사용하지 않고 정말 무작위 초기화부터 결과를 만드는 비용

그러므로 PoC 보고서에 “2시간 재현 성공”이라고 쓰려면 정확한 범위를 붙여야 한다. 예를 들어 “공식 mini SFT 데이터, upstream commit `96de8920ad12`, RTX 3090 1장, BF16, SFT 1 epoch, 데이터 준비 제외”처럼 실행 계약을 적는다. 같은 명령이 Apple Silicon, CPU, 다른 CUDA 세대에서 실행된다는 사실만으로 시간과 loss가 같아지지는 않는다. 공개 issue에도 Apple Silicon 지원 질문이 남아 있고 README 역시 CPU·MPS는 속도와 호환성이 크게 다를 수 있다고 경고한다.

[AirLLM 저VRAM 추론 글](/posts/airllm-low-vram-layer-streaming/)에서 큰 모델이 4GB VRAM에 들어가는 것과 사용 가능한 속도로 일하는 것을 구분했듯, MiniMind에서도 학습 완료와 학습 가치가 다르다. 짧은 시간 안에 loss가 내려가고 대화 문장이 생성돼도, 데이터 암기·평가 오염·불안정한 seed 때문에 일반화가 약할 수 있다. 교육용 성공은 큰 모델 수준의 답변 품질이 아니라 **각 단계의 변화가 어떤 출력 차이를 만들었는지 설명할 수 있는가**로 판정해야 한다.

## 데이터가 공개돼 있다는 것과 계보가 충분하다는 것은 다르다

README는 pretraining, SFT, RLAIF, agent RL용 데이터를 ModelScope에서 내려받도록 안내하고, 수집·증류·정제·중복 제거된 데이터라고 설명한다. 그러나 저장소의 `dataset/dataset.md`는 파일을 현재 디렉터리에 두라는 짧은 안내에 그친다. 학습 코드가 받는 것은 로컬 JSONL 경로이므로, 사용자가 별도 manifest를 만들지 않으면 어떤 파일 revision과 hash가 결과를 만들었는지 checkpoint만으로 복원하기 어렵다.

교육 실험에서도 최소한 다음을 남기는 편이 좋다.

1. 데이터 파일의 원본 URL, 다운로드 시각, 크기와 SHA-256
2. 샘플 수, 필드 schema, 언어·길이 분포와 중복 제거 기준
3. train·validation·benchmark 사이의 중복 검사 결과
4. tokenizer 파일 hash와 special token 목록
5. 모델 config, seed, dtype, batch·accumulation, optimizer와 warmup 값
6. 코드 commit, Python·PyTorch·CUDA·driver와 GPU 모델
7. 각 checkpoint의 입력 manifest와 평가 결과

특히 공개 데이터가 “고품질”이라는 설명만으로 라이선스·개인정보·출처 검토가 끝나지는 않는다. 코드 저장소의 Apache-2.0은 외부 데이터와 공개 model weight의 이용 조건을 자동으로 덮지 않는다. 사내 데이터로 바꿀 때는 PII, 저작권, 삭제 요청, 외부 관측 서비스 전송 범위를 별도 계약으로 관리해야 한다. SwanLab 또는 W&B 호환 기록을 켜면 run name과 metric뿐 아니라 오류·경로·샘플이 외부 서비스로 나가는지도 확인해야 한다.

## checkpoint resume는 편의 기능이 아니라 복구 실험 대상이다

MiniMind는 model, optimizer, scaler, epoch, step과 관측 run ID를 `checkpoints` 아래에 저장하고 `--from_resume 1`로 자동 복구한다. 다른 GPU 수에서의 복구도 지원한다고 문서화한다. 최근 commit이 warmup을 one-based training step과 맞추도록 수정한 사실은 resume와 scheduler 검증이 왜 필요한지 보여 준다. step 계산이 하나 어긋나도 짧은 데모에서는 눈에 띄지 않지만 learning-rate 곡선과 최종 결과는 달라질 수 있다.

복구를 믿으려면 정상 실행만 확인해서는 안 된다. 같은 seed와 manifest로 다음 세 경로를 비교한다.

- 중단 없이 끝까지 학습한 기준 run
- epoch 중간에 종료한 뒤 같은 GPU 수로 재개한 run
- 가능하면 다른 GPU 수 또는 batch 구성을 사용해 재개한 run

세 결과의 최종 step, learning-rate sequence, optimizer state, loss 곡선, checkpoint hash와 평가 분포를 비교한다. bitwise 동일성이 항상 가능한 것은 아니지만 허용 오차와 원인을 설명할 수 있어야 한다. resume 뒤 데이터 sampler가 같은 샘플을 건너뛰거나 반복하지 않는지, 관측 run이 새 실험으로 갈라지지 않는지도 본다.

이 검증은 [NVIDIA Model Optimizer의 양자화 배포 글](/posts/nvidia-modelopt-llm-quantization-pipeline/)에서 checkpoint 파일 생성과 artifact 완전성을 분리한 원칙과 같다. 저장 파일이 존재하는 것보다 모델·optimizer·scheduler·데이터 위치가 같은 학습 상태를 가리키는지가 중요하다.

## 평가는 좋은 대답 몇 개가 아니라 단계별 가설을 검증해야 한다

`eval_llm.py`는 기본 prompt 묶음과 대화형 입력, 생성 속도 표시를 제공한다. README는 C-Eval, C-MMLU, OpenBookQA 같은 외부 benchmark 지원도 안내한다. 그러나 64M 규모 모델을 대형 상용 모델과 같은 점수표에서 경쟁시키는 것은 교육 효과를 흐릴 수 있다. 더 유용한 평가는 학습 단계가 의도한 능력을 실제로 추가했는지 확인하는 것이다.

- pretraining 뒤에는 다음 token loss, 반복·붕괴, 기본 문법과 tokenizer coverage를 본다.
- SFT 뒤에는 instruction format 준수, 역할 혼동, 짧은 사실 질의와 코드 형식 오류를 비교한다.
- tool-call 데이터 뒤에는 JSON schema와 tool 이름·인자 정확도를 검사한다.
- thinking token이나 RL 단계 뒤에는 정답률뿐 아니라 길이, 무한 반복, 보상 해킹과 거부 동작을 본다.
- long-context 설정은 `max_new_tokens` 숫자가 아니라 실제 context 길이별 perplexity와 retrieval 정확도로 검증한다.

inference 스크립트도 `max_new_tokens=8192`가 모델의 실제 장문 능력을 뜻하지 않는다고 주석으로 경고한다. 입력 인자가 크다는 사실과 학습된 위치 범위에서 일관된 출력을 만드는 것은 다르다. 같은 이유로 benchmark 평균 하나보다 단계 전후의 paired prompt 결과와 실패 유형을 저장하는 편이 낫다.

## 개인 GPU PoC는 성능 데모가 아니라 실험 원장을 만든다

![MiniMind 실습을 재현 가능한 학습 실험으로 승격하는 의사결정 게이트](https://heracles-jo.github.io/assets/img/posts/minimind-small-llm-training-reproducibility/experiment-gates.svg)
_그림 2. “문장이 생성됐다”를 완료로 보지 않고 환경·데이터·복구·평가 증거가 함께 남을 때만 다음 학습 단계로 이동한다._

첫 실험은 모든 RL 단계를 한 번에 돌리기보다 pretraining과 SFT 두 단계로 좁힌다. mini dataset을 사용하되 원본 hash와 샘플 통계를 남기고, commit과 환경을 container 또는 lockfile로 고정한다. 기준 run 하나를 만든 뒤 seed 변경, 의도적 중단·resume, 데이터 일부 변경을 각각 독립 실험으로 수행한다.

| 검증 영역 | 최소 측정값 | 중단 조건 예시 |
|---|---|---|
| 환경 재현성 | commit, dependency lock, CUDA·driver, GPU, 실행 명령 | 같은 환경을 다시 만들 수 없거나 암묵적 최신 버전에 의존 |
| 데이터 계보 | URL·hash·schema·샘플 수·중복과 split 검사 | 어떤 파일이 학습에 들어갔는지 checkpoint에서 역추적 불가 |
| 학습 안정성 | loss, gradient norm, LR, tokens/sec, peak VRAM, seed 편차 | NaN·붕괴·반복이 발생하거나 seed 하나만 성공 |
| 복구 | 중단 지점, resume 후 step·sampler·optimizer, 완료 시간 | 샘플 중복·누락 또는 LR 불연속을 설명할 수 없음 |
| 단계별 품질 | pretrain→SFT paired eval, 형식 준수, 실패 유형 | 정성 샘플은 좋아졌지만 holdout 품질이 악화 |
| 공급망·보안 | 데이터·weight·package hash, remote code, telemetry·secret | 출처 미확인 파일 실행 또는 token·데이터 외부 전송 |
| 비용 | 준비·학습·평가 시간, GPU·스토리지·재시도 비용 | 2시간 주장과 실제 end-to-end 비용 범위를 구분하지 못함 |

성공선은 “ChatGPT 같은 답변”이 아니다. 팀원이나 학습자가 일주일 뒤 빈 환경에서 같은 데이터와 설정으로 실험을 재구성하고, 중단을 복구하며, SFT가 바꾼 행동과 바꾸지 못한 행동을 설명할 수 있어야 한다. 그 조건을 충족하면 작은 모델의 제한된 품질은 오히려 장점이 된다. 거대한 모델의 능력에 가려지는 tokenizer, mask, scheduler, optimizer, checkpoint 오류가 더 잘 드러나기 때문이다.

MiniMind는 프로덕션용 범용 LLM의 대체재라기보다 **학습 파이프라인을 손으로 만질 수 있는 축소 실험실**에 가깝다. Dense·MoE 구조와 pretraining부터 RL까지 넓은 범위를 하나의 코드베이스에서 볼 수 있고, 64M 규모는 개인이 실패를 반복할 여지를 준다. 반면 데이터 계보는 사용자가 보강해야 하고, 외부 package·model·remote code의 공급망과 관측 서비스 경계도 남는다. 빠르게 바뀌는 main branch와 과거 checkpoint 호환성은 버전 고정 없이 따라가면 실습 결과를 흔들 수 있다.

따라서 도입 판단은 “2시간 만에 모델을 만들 수 있는가”가 아니라 세 질문으로 내리는 편이 정확하다. **2시간이라는 숫자의 측정 범위를 명시했는가, 데이터·코드·환경·checkpoint를 다시 연결할 수 있는가, 단계별 평가로 무엇을 배웠는지 반증할 수 있는가.** 이 세 질문에 증거로 답할 수 있을 때 MiniMind 실습은 짧은 데모를 넘어 LLM 학습 시스템을 이해하는 재현 가능한 교육 자산이 된다.

## 1차 자료와 확인 범위

- [MiniMind 공식 저장소와 README](https://github.com/jingyaogong/minimind)
- [영문 README와 2시간 측정 범위](https://github.com/jingyaogong/minimind/blob/master/README_en.md)
- [pretraining 스크립트](https://github.com/jingyaogong/minimind/blob/master/trainer/train_pretrain.py), [full SFT 스크립트](https://github.com/jingyaogong/minimind/blob/master/trainer/train_full_sft.py)
- [평가·대화 스크립트](https://github.com/jingyaogong/minimind/blob/master/eval_llm.py), [의존성 목록](https://github.com/jingyaogong/minimind/blob/master/requirements.txt)
- [Apache-2.0 LICENSE](https://github.com/jingyaogong/minimind/blob/master/LICENSE)
- [최근 commits](https://github.com/jingyaogong/minimind/commits/master/), [공개 issues](https://github.com/jingyaogong/minimind/issues), [v2 release](https://github.com/jingyaogong/minimind/releases/tag/v2)

Trending·GitHub 수치와 저장소 상태는 2026년 12월 3일 08시 5분 KST 전후 확인한 공개 페이지와 API 스냅샷이다. 실제 실습 전에는 사용할 commit, 데이터 파일, PyTorch·CUDA 조합과 현재 공식 문서를 다시 확인해야 한다.
