# GPU 16GB 2장으로 Qwen4 35B A3B 서빙하기

2026년 12월 4일에 Qwen4 35B A3B이 출시되고 vLLM으로 Qwen4 35B A3B를 올렸다.

서버는 합계 32GB인 GPU 두 장이고, Qwen4 35B A3B의 공식 FP8 체크포인트는 N-gram 임베딩 테이블을 포함해 약 60GB 수준이어서 오프로드를 해도 32GB에는 추가할 수가 없었다. 그래서 4비트(NVFP4) 공개 체크포인트를 올렸고 N-gram은 RAM에 올렸다, 올린 뒤에는 GPU에 남은 메모리 약 4 GiB로 긴 요청 여러 건을 동시에 처리하도록 튜닝했다.

목표는 4.5만 토큰의 동시요청 5건을 처리하는것을 기준으로 잡았고, 결과적으로 초당 136-149토큰을 처리할 수 있었다.


| 지표                     | 값             |
| ---------------------- | ------------- |
| decode 속도(단일 요청, MTP2) | 136-149 tok/s |
| 처리량(동시 5건 합계)          | 444-448 tok/s |
| prefill 속도             | 약 6,400 tok/s |
| 최대 context 길이          | 413,952토큰     |




### 서버

서버는 RTX 5060 Ti 16GB 두 장과 호스트 RAM 60 GiB로 구성되어 있고, vLLM이 GPU 한 장에서 사용할 수 있는 메모리는 15.54 GiB다.  
두 GPU는 P2P(GPU 간 직접 통신)를 지원하지 않아서, 모델을 나눠 올리면 GPU 간 통신이 호스트를 경유한다.

![image](https://github.com/user-attachments/assets/02d9e716-1f71-4070-843a-fc44730ed89f)

### 모델

처음 후보는 Qwen 3.8 27B, Inkling 2 Mini, Qwen4 35B A3B 세 가지였다.  
세 후보를 직접 측정해 비교하지는 않았고, 올릴 수만 있다면 Qwen4 35B A3B가 가장 나은 선택지라고 판단해 이 모델을 골랐다.  

Qwen4 35B A3B는 GPU 두 장의 합계 32GB보다 크다.  
이 모델은 전체 파라미터가 35B이고 토큰마다 약 3B만 활성화되는 MoE 모델이다.  
체크포인트는 모델 본체와 n-gram 임베딩 두 부분으로 나뉘고, 포맷별 크기는 다음과 같다.


| 포맷              | 모델 본체   | n-gram 임베딩 | 합계                      |
| --------------- | ------- | ---------- | ----------------------- |
| BF16(원본)        | 72.7GB  | 약 41GB     | 약 113.6GB               |
| FP8(공식 레시피)     | 39.7GB  | 20.5GB     | 약 60.2GB                |
| NVFP4(공개 체크포인트) | 26.38GB | 20.48GB    | 46.86GB(받은 파일은 46.92GB) |


목적은 모델을 GPU 두 장 안에 올리는 것이고, 기준은 모델 본체가 GPU 합계 32GB 안에 들어가는 포맷이다.  
FP8 기본 구성의 최소 VRAM이 48GB여서  
임베딩을 호스트 RAM에 빼도 본체만 39.7GB라 32GB를 넘으므로 후보에서 빠졌다.  
FP8 가중치 일부를 `--cpu-offload-gb`로 호스트 RAM에 offload하는 방법도 있었지만, 매 forward마다 가중치를 GPU로 옮겨 느리다는 보고가 있어 테스트하지 않았다.

그래서  
허깅페이스에서 찾은 NVFP4 공개 체크포인트를 vLLM으로 올렸다.

![image](https://github.com/user-attachments/assets/c754f7ca-7131-4535-bc8a-d760f8e5824e)

![image](https://github.com/user-attachments/assets/93ad67d2-6d5d-4c2e-9db1-ace21eadfbee)

### 통신 설정

TP 2로 나눠 올리면 두 GPU가 레이어마다 통신해야 하는데, 이 서버는 P2P가 안 된다.


| 옵션                            | 기본값                                    | 이 서버 값          | 효과                                                               |
| ----------------------------- | -------------------------------------- | --------------- | ---------------------------------------------------------------- |
| `NCCL_P2P_DISABLE`            | 설정하지 않음(GPU 간 통신 라이브러리인 NCCL이 P2P를 시도) | 1(P2P를 시도하지 않음) | GPU 간 전송이 호스트를 경유한다. 기동은 안정되고 레이어마다의 통신이 느려져 decode 속도가 떨어질 수 있다 |
| `--disable-custom-all-reduce` | 미적용(vLLM이 직접 구현한 all-reduce 사용)        | 적용              | vLLM 자체 all-reduce(P2P가 있어야 동작)를 쓰지 않고 NCCL로 통신한다                |


![image](https://github.com/user-attachments/assets/67ccf7fa-98ed-4ede-913b-f93ed9ad85c4)

## 메모리 튜닝

GPU 한 장에서 가중치를 빼면 약 3.95 GiB가 남는다. 남은 메모리를 아래 항목이 나눠 사용한다.


| 항목                            | 크기                                                                               |
| ----------------------------- | -------------------------------------------------------------------------------- |
| 가중치                           | 11.59 GiB(장당)                                                                    |
| KV pool(GPU pool)             | warmup 뒤 0.2 GiB, 나중에 1.2 GiB를 직접 지정                                             |
| activation 임시 메모리             | warmup 때 1.74 GiB를 확보                                                            |
| CUDA graph                    | 0.17 GiB(`--max-num-seqs 5`일 때)                                                  |
| FlashInfer autotune           | 514 MiB를 요청                                                                      |
| MTP와 HiSparse의 staging buffer | 측정하지 않음(MTP 3은 첫 요청에서 종료, MTP 2는 처음에 21 MiB가 부족했고 `expandable_segments` 설정으로 통과) |


![image](https://github.com/user-attachments/assets/e6552fba-4d65-470a-a1df-bf219471a17b)

### KV cache

요청을 받으려면 KV cache(이미 계산한 토큰의 key와 value를 GPU에 보관하는 공간)가 필요하고, 이 공간을 KV pool이라고 부르며 크기를 토큰 수로 센다.

처음 통과 기준은 5건 x 4만 토큰 x 여유 1.2배로 계산한 KV pool 24만 토큰이었다.  
공식 레시피와 같은 최소 구성으로 올리니 KV pool은 26,161토큰(기준의 11%)이었고 요청 하나의 최대 길이도 25,344토큰이어서 4만토큰 요청은 받을 수 없었다.

![image](https://github.com/user-attachments/assets/5e6580d9-d2ad-463b-97d8-10f289bfc00c)

Qwen4용으로 공개된 vLLM Docker 이미지(`vllm/vllm-openai:qwen4`)는 extensible KV cache 방식이라서 가중치를 올리고 warmup과 CUDA graph 캡처를 마친 뒤 실제로 남은 메모리로 KV pool이 정해진다.  
warmup 때 activation 임시 메모리 1.74 GiB가 잡혀 있고, 설명되지 않는 약 1.0 GiB가 더 빠졌다.

토큰당 KV 크기도 공개 자료로 계산한 값의 약 2배(약 8 KiB)였다.


| 옵션                 | 기본값              | 선택지              | 이 서버 값                                                   | 효과                                                                                      |
| ------------------ | ---------------- | ---------------- | -------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `--kv-cache-dtype` | auto(BF16)       | auto, fp8, nvfp4 | 처음 nvfp4, HiSparse를 붙이며 fp8(HiSparse가 NVFP4 KV를 지원하지 않음) | nvfp4에서 fp8로 바꾸면 토큰당 KV가 약 1.78배(환산 추정)로 커져 같은 pool의 토큰 수가 줄고, 품질은 소폭 오를 수 있으나 측정하지 못했다 |
| `--max-model-len`  | 모델 설정(1,048,576) | 숫자 또는 `auto`     | `auto`                                                   | 올리면 긴 요청을 받는 대신 기동 조건이 엄격해지고, 내리면 긴 요청이 거부된다. `auto`는 pool에 맞춰 길이를 줄여 기동하고 그 값을 로그에 남긴다 |
| `--max-num-seqs`   | 256              | 숫자               | 5(GPU 메모리가 부족해 CUDA graph 메모리를 줄이려고 낮춤)                  | 올리면 동시 처리가 늘고 CUDA graph와 요청별 상태 메모리가 늘며, 내리면 메모리 부담이 줄고 대기가 늘어난다                       |


NVFP4 KV로 시작한 것은 공식 레시피의 기본값을 따른 것이다(모델이 NVFP4 KV로 학습되었고 BF16보다 약 3.6배 작다).

### HiSparse

KV pool이 통과 기준의 11%인데 GPU 메모리는 더 늘릴 수 없었다.  
목적은 GPU 메모리를 늘리지 않고 pool을 키우는 것이다.

HiSparse를 쓰려면 fp8과 BF16 중에서 골라야 했고, BF16은 크기가 약 2배라 host pool 비용이 커지며, fp8과 BF16의 품질이 차이가 크지않다는 내용이 있어서 fp8로 정했다.


| 옵션                               | 기본값 | 이 서버 값            | 효과                                |
| -------------------------------- | --- | ----------------- | --------------------------------- |
| `--kv-transfer-config`(HiSparse) | 미적용 | `host_pool_gib` 4 | 올리면 수용 토큰이 늘고 RAM 여유가 줄며, 내리면 반대다 |


`host_pool_gib`는  
임베딩 때문에 호스트 RAM 여유가 이미 16-21 GiB뿐이었고, fp8 KV와 host pool 4 GiB로 KV pool은 131,612토큰(5.0배)이 되었다.

![image](https://github.com/user-attachments/assets/df702652-5ab6-48d1-83f1-894b48b14f39)

### GPU pool 지정

KV pool이 13만 토큰으로 커졌는데도 동시 장문 요청이 처리되지 않았다. 동시에 처리되는 요청이 1-2건이었고, preemption이 80번 일어났으며, 요청 하나가 끝나는 데 31-83초가 걸렸다.

원인을 찾으려고 로그를 보니 GPU 쪽 pool이 warmup 전 3.0 GiB에서 warmup 뒤 0.2 GiB로 줄어 있었다.  
요청마다 GPU에 두어야 하는 상태(indexer key, GDN state, hot buffer)가 있어서 동시 처리는 KV pool의 전체 토큰 수가 아니라 GPU에 남는 pool(GPU pool)이 정하고 있었고, HiSparse를 붙인 뒤에도 GPU pool은 0.2 GiB(196블록)에 머물렀다.  
그래서 `--kv-cache-memory`로 GPU pool 크기를 1 GiB로 직접 정했다. 이 옵션을 주면 vLLM이 warmup 뒤 남은 메모리로 pool 크기를 정하는 계산을 건너뛰고 지정한 크기를 그대로 쓴다.

![image](https://github.com/user-attachments/assets/52e892aa-4ea3-4b0e-80fe-04a22bcf4bed)


| 옵션                  | 기본값                  | 이 서버 값             | 효과                                                                     |
| ------------------- | -------------------- | ------------------ | ---------------------------------------------------------------------- |
| `--kv-cache-memory` | 미적용(기동 중 프로파일링으로 결정) | 1 GiB(나중에 1.2 GiB) | 값이 크면 activation 임시 메모리가 모자라 메모리 부족이 나고, 작으면 pool이 모자라 preemption이 생긴다 |


이 값을 지정하자 GPU pool이 196블록에서 991블록이 되었고, preemption이 0이 되었으며, 4.4만-4.75만 토큰 요청 5건이 18-22초에 끝났다.

prefix caching은 이미 켜져 있었고, 같은 입력의 두 번째 요청이 5.3초에서 1.5초로 줄었다.

4.4만 토큰 단일 요청은 6.3초였고, cache 없이 측정한 prefill 속도는 초당 약 6,150-6,400토큰이었다.

같은 서버에서 처음 구성(NVFP4 KV, GPU만), fp8 KV와 HiSparse, GPU pool 1 GiB 지정을 비교하면 다음과 같다.


| 지표                        | 처음 구성  | fp8 KV와 HiSparse | GPU pool 지정 |
| ------------------------- | ------ | ---------------- | ----------- |
| KV pool(토큰)               | 26,161 | 131,612          | 418,175     |
| 최대 요청 길이(토큰)              | 25,344 | 130,944          | 413,952     |
| 동시 장문 5건(입력 2.4만-2.6만) 합계 | 실행 불가  | 15.4 tok/s       | 104.6 tok/s |
| 요청별 소요 시간                 | 실행 불가  | 31.0-83.3초       | 12.0-12.2초  |
| preemption                | 해당 없음  | 80               | 0           |
| GPU 사용(MiB, 장당)           | 13,094 | 13,102           | 14,744      |
| 호스트 RAM used              | 39 GB  | 44 GB            | 44 GB       |


![image](https://github.com/user-attachments/assets/64c851a6-0a49-48d5-b83a-2fbf0a37c754)

![image](https://github.com/user-attachments/assets/853e7b22-7b46-475b-90e5-520ed9020b50)

## 속도와 안정성

### 배치 토큰 한도

병목이 GPU 연산으로 옮겨 간 뒤에도 4.4만 토큰 요청 5건이 끝나는 데 18초 안팎이 걸렸다.  
목적은 prefill 시간을 줄이는 것이고, 후보는 `--max-num-batched-tokens`를 기본값 2048에서 4096으로 올리는 것이었다.

이 값은 한 번에 처리하는 토큰 총량이라 올리면 prefill 단계 수가 줄어 첫 토큰이 빨라지지만, decode 중인 요청의 토큰 간 지연이 prefill에 밀려 늘고 activation 메모리가 커진다. 이 서버는 GPU pool을 `--kv-cache-memory`로 고정해 두어서 KV pool 대신 남는 GPU 메모리가 줄어든다.  
기대는 prefill이 약 23단계에서 약 12단계로 줄어 시간이 짧아지는 것이었다.

4096으로 올려도 prefill은 줄지 않았고(prefill 속도 초당 약 6,150토큰으로 기본값과 같은 수준), GPU 메모리만 장당 544 MiB 더 사용해서 기본값(2048)으로 되돌렸다.

![image](https://github.com/user-attachments/assets/6f6d58bf-8483-441b-934c-ab7d8111489d)

### MTP

reasoning(모델이 답변 전에 생각 과정을 먼저 출력하는 모드)을 켠 실제 사용 조건에서는 시간이 decode에 몰렸다. reasoning을 켜자 단순 요약 요청 하나에도 출력이 약 1,400-2,700토큰이 되어 decode가 시간의 대부분이 될 것으로 보였다.

decode 속도를 올리기 위해 MTP(multi-token prediction)를 적용했다.  
체크포인트에 들어 있는 모듈이 다음 토큰 여러 개(draft token)를 제안하고 target model이 한 번에 검증해서, 맞은 만큼 토큰을 한꺼번에 얻는 speculative decoding 방식이다.  
decode는 memory-bound라서 verify 한 번으로 토큰을 여러 개 얻으면 단일 요청 속도가 오른다.

![image](https://github.com/user-attachments/assets/0eb78513-4b28-4c5b-980f-b799d8befdc6)

MTP를 붙이기 전에 reasoning을 켜고 입력 3만 토큰 요청 5건을 동시에 보내니 출력이 요청당 1,353-2,695토큰이었다.  
요청 하나의 39-54초 중 prefill은 약 2-2.5초이고 나머지 35-50초가 decode였다.


| 옵션                              | 기본값              | 레시피 값                      | 이 서버 값 | 효과                                                                                                                                              |
| ------------------------------- | ---------------- | -------------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `--speculative-config`          | 끔                | `num_speculative_tokens` 3 | 2      | 올리면 한 번에 제안하는 draft token이 늘지만 뒤쪽 draft token일수록 acceptance rate가 낮고(24GB 카드 보고는 위치별 약 0.5-0.7, 0.2-0.3, 0.05) 메모리 요구가 늘며, 내리면 메모리는 줄고 이득이 작아진다 |
| `--disable-flashinfer-autotune` | 미적용(autotune 실행) | 적용                         | 적용     | 빼면 기동 warmup 때 FlashInfer가 더미 입력으로 커널 설정을 벤치마크해 고르므로 prefill이 빨라질 수 있으나 warmup 메모리를 더 사용한다                                                      |


레시피는 `--disable-flashinfer-autotune`이 기동 속도를 위한 옵션이고 최고 prefill 속도가 필요하면 빼라고 안내한다.  
이 옵션을 빼고 autotune을 켜서 테스트했지만, 이 부하에서는 요청 시간이 18.3-19.2초로 켜기 전(18.4-18.9초)과 같았다.

레시피 값인 MTP 3부터 붙였지만 메모리가 모자라 실패했고, MTP를 1부터 다시 올렸다.


| 시도                                             | 결과                                                      | 다음 조치                    |
| ---------------------------------------------- | ------------------------------------------------------- | ------------------------ |
| MTP 3, autotune 켬                              | 기동 중 메모리 부족(autotune이 514 MiB 요청, 여유 364.75 MiB)        | autotune 끔               |
| MTP 3, autotune 끔                              | 기동은 통과, 첫 요청에서 메모리 부족으로 엔진 종료(512 MiB 요청, 여유 약 405 MiB) | MTP 1로 낮춤                |
| MTP 1, GPU pool 0.9 GiB                        | 통과, 단일 요청 123-125 tok/s                                 | MTP 2로 올림                |
| MTP 2, GPU pool 0.9 GiB                        | 요청 처리 중 21 MiB 부족                                       | `expandable_segments` 추가 |
| MTP 2, `expandable_segments`, GPU pool 1.2 GiB | preemption 0, 단일 요청 136-149 tok/s                       | 최종                       |


![image](https://github.com/user-attachments/assets/c15d7ab1-53f1-4ef5-8a46-603e68428782)

MTP 2에서 21 MiB가 모자랐을 때 오류문을 보니 PyTorch가 예약(reserved)만 하고 할당하지 않은 메모리(677 MiB)가 요청한 512 MiB보다 컸다.  
합계는 충분한데 연속 공간이 없는 fragmentation으로 보고 `PYTORCH_ALLOC_CONF=expandable_segments:True`를 추가했다.

이 설정으로 GPU 사용량이 약 434 MiB 줄어 GPU pool을 0.9에서 1.2 GiB로 늘렸고,  preemption이 0이 되었다.

그 결과 단일 요청은 약 92에서 136-149 tok/s, 동시 5건 합계는 약 312에서 444-448 tok/s가 되었다.

![image](https://github.com/user-attachments/assets/2004a123-6d93-4522-a458-57422f7ae0cd)

공식 레시피에 있던 tool call parser와 reasoning parser도 함께 추가했다.  
tool call과 reasoning 관련 옵션 세 개(`--enable-auto-tool-choice`, `--tool-call-parser qwen4`, `--reasoning-parser qwen4`)는 기본값이 없다.

tool call parser는 모델이 만든 도구 호출 문자열을 API의 `tool_calls`로 바꾸고, reasoning parser는 reasoning 구간을 `content`에서 분리한다. 없으면 애플리케이션에서 도구 호출을 직접 파싱해야 하고 reasoning 글이 답변 본문에 섞이므로 레시피대로 추가했다.

### 확인

환경 변수의 효과는 한 번 더 확인했다.  
worker 프로세스의 환경 변수 목록에는 `PYTORCH_ALLOC_CONF`가 보이지 않았지만, 변수를 빼고 올리면 첫 요청에서 메모리 부족이 나서 유지했다.  
vLLM은 KV connector와 `expandable_segments`를 함께 사용하면 기동을 거부하는데, 이 검사가 옛 환경 변수 이름(`PYTORCH_CUDA_ALLOC_CONF`)만 확인해서 이 서버는 통과했고 측정하는 동안 오류는 없었다.  
vLLM이 이 조합을 막는 이유는 GPU 메모리를 다시 매핑하면 KV connector가 고정해서 등록한 GPU 메모리가 낡은 페이지를 가리키게 되기 때문인데, HiSparse가 고정하는 것은 호스트 RAM의 host pool이라 이 서버에는 해당하지 않는다고 판단했다.

이 구성으로 동시 1-5건, 입력 길이를 섞은 무작위 영어 단어 프롬프트를 30분 동안 보내니 요청 605건이 모두 성공했고 preemption이 0이었다. 실제 질의와 다른 프롬프트라는 한계가 있다.  
서버를 재부팅한 뒤에도 같은 성능이 나오는 것을 확인했다.

## 답변 품질

서버 속도를 확인한 뒤 질문 20문항으로 답변을 읽어 보니 한국어 답변에 한자, 일본어 가나, 러시아어 글자가 섞여 있었다.  
한자, 가나, 키릴, 베트남어 확장 라틴, 태국 글자 등등 20문항 중 13개 답변이 그랬다.

원인 후보는 sampling temperature, 프롬프트, MTP, 양자화였고, 기준은 6개 질문을 3번씩 보내 받은 답변 18개 중 글자가 섞인 답변의 수였다.  
조건을 하나씩 바꿔 측정했고 조건마다 1회씩만 실행했다.


| 조건                            | 섞인 답변(18개 중) | 해석                                          |
| ----------------------------- | ------------ | ------------------------------------------- |
| temperature 1.0(레시피 권장도 1.0)  | 16           | 기준                                          |
| temperature 0.6               | 11           | 줄지만 없어지지 않는다. temperature는 정도를 줄일 뿐 원인이 아니다 |
| temperature 0.3               | 12           | temperature 0.6과 비슷하다                       |
| temperature 1.0과 "한국어로만" 프롬프트 | 18           | 조각 수는 64에서 52로 줄었으나 효과가 없다고 판단했다            |
| MTP 끔                         | 16           | MTP와 무관하다                                   |


temperature를 낮춰 본 것은 양자화 모델이 같은 temperature에서 원본보다 확률 분포가 평평하다는 보고에서 나온 시도였다.  
그런데 체크포인트의 양자화 설정 파일을 직접 확인하니 `lm_head`와 `embed_tokens`와 attention과 router는 양자화에서 빠져 BF16이었고, 같은 증상이 원본 BF16, 공식 FP8, NVFP4, GGUF에서 vLLM, SGLang, llama.cpp 모두 보고되어 있었다.

원인은 서버 설정보다 원본 모델의 출력층(`lm_head`)이 한국어 문장 중간에 다른 언어 토큰을 생성하는 데 있을 가능성이 가장 높다고 판단했다.  
그래서 서버 옵션 대신 출력층을 고치는 쪽으로 방향을 바꿨다.

공개된 `lm_head` LoRA 어댑터(rank 37, apache-2.0)를 BF16 `lm_head`에 오프라인으로 병합(merge)한 체크포인트를 별도 디렉터리에 만들었다.  


병합본으로 서버를 올리니 질문 6개의 답변 18개에서 섞인 것이 16개에서 2개로, 20문항은 13개에서 0개로 줄었다.  
서버 옵션은 바꾸지 않았고 속도와 MTP acceptance rate도 눈에 띄게 달라지지 않았다.

![image](https://github.com/user-attachments/assets/6d1b566f-2458-4fd5-89f5-73c9e8f8b0e8)

## 결과

![image](https://github.com/user-attachments/assets/cc27bbff-0501-4b26-b1d8-f2517edf4cc9)

![image](https://github.com/user-attachments/assets/3ec86da7-415f-4745-b22b-1927cb8f9971)

이후 vLLM 앞에 LiteLLM을 추가했고, 지금은 agent application이 LiteLLM에 요청하고, LiteLLM이 이 서버를 호출한다. 

![image](https://github.com/user-attachments/assets/147070a5-a814-417c-a5b6-28ad25803589)

```text
모델        Qwen4-35B-A3B NVFP4 + lm_head LoRA 병합, TP 2
KV cache    fp8, GPU pool 1.2 GiB 고정(--kv-cache-memory), HiSparse host pool 4 GiB
speculative decoding  MTP 2, FlashInfer autotune 끔
요청 수     --max-num-seqs 5
통신        NCCL P2P 끔, 자체 all-reduce 끔
환경 변수    PYTORCH_ALLOC_CONF=expandable_segments:True
```

이 구성을 실행하는 Docker 명령이다. 맨 위 두 변수의 값은 예시이고, 자기 서버의 경로로 바꿔 실행한다.

```bash
MODEL_DIR=/data/models                        # 체크포인트가 있는 서버 폴더
MODEL_NAME=Qwen4-35B-A3B-NVFP4-lmhead-merged  # lm_head를 병합한 체크포인트 디렉터리

docker run -d --name qwen4 --gpus all --ipc=host \
  -p 127.0.0.1:8000:8000 \
  -v "$MODEL_DIR":/models:ro \
  -e NCCL_P2P_DISABLE=1 \
  -e PYTORCH_ALLOC_CONF=expandable_segments:True \
  -e VLLM_ENGINE_READY_TIMEOUT_S=3600 \
  vllm/vllm-openai:qwen4 \
  /models/"$MODEL_NAME" \
  --served-model-name qwen4 \
  --trust-remote-code \
  --tensor-parallel-size 2 \
  --quantization modelopt_mixed \
  --disable-custom-all-reduce \
  --kv-cache-dtype fp8 \
  --attention-config.indexer_kv_dtype fp8 \
  --kv-cache-memory=1288490189 \
  --kv-transfer-config '{"kv_connector":"HiSparseConnector","kv_role":"kv_both","kv_connector_extra_config":{"host_pool_gib":4}}' \
  --speculative-config '{"method":"mtp","num_speculative_tokens":2,"index_share_for_mtp_iteration":true}' \
  --max-model-len auto \
  --max-num-seqs 5 \
  --language-model-only \
  --enable-prefix-caching \
  --disable-flashinfer-autotune \
  --enable-auto-tool-choice \
  --tool-call-parser qwen4 \
  --reasoning-parser qwen4
```
