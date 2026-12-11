# LLM 봇 도입

이전에 Slack을 도입하고 Grafana로 시스템 모니터링을 구축했었는데, 이번에는 담당자가 바뀌거나 자리에 없어도 프로젝트의 결정 이력, 업무 규칙, 코드, 데이터를 물어볼 수 있게 Slack에 LLM 봇을 만들었다.  

로컬 LLM을 선택한 이유는 일단 회사에서 운영 가능했던 GPU 서버(5060 TI x2)가 있기도 했고 일단 현재 스펙으로 가능성을 확인해보고 싶었다.  
모델은 Qwen 3.8 27B고, 서버 가격은 GPU 두장에 약 200만원 + 나머지 300만원해서 총 500만원정도 되었던거같다.  
적용해본 결과 아주 만족스러울만한 결과를 보여주었다.

<img width="802" height="418" alt="image" src="https://github.com/user-attachments/assets/bdec943a-6e64-420f-81f2-4329b4fa55fc" />


## 고정 파이프라인으로 만든 첫 프로토타입

처음에 LLM 봇을 만들 계획을 세우고 개발했을때는 고정된 파이프라인으로 LLM 봇을 개발했다.

해당 파이프라인은 질문이 들어오면 정해진 순서대로 종류와 의도를 판단하고, 근거를 모아 답변을 생성하고, 문장마다 citation verification으로 확인하는 파이프라인이었다.

<img width="1240" height="1410" alt="image" src="https://github.com/user-attachments/assets/5ce6cf69-ff14-480e-b383-bf2e9339b7f9" />

<img width="1160" height="1170" alt="image" src="https://github.com/user-attachments/assets/d8993e20-b8f0-40fe-af9e-0f57cb05de2d" />

단계별로 풀어보자면 다음과 같다. 

### 수신

멘션한 질문이 allowlist와 채널 설정을 통과하면 큐에 들어가고, worker thread가 하나씩 처리한다.

```text
if 멘션도 아니고 thread 답글이나 채널 전체 응답 설정도 아님: 무시
if 사용자가 allowlist에 없음: "확인되지 않은 사용자" 안내
if 채널에 연결된 프로젝트가 없음: "연결 없음" 안내
else: 큐에 넣는다
```

### 1. 질문 분류

<img width="1240" height="420" alt="image" src="https://github.com/user-attachments/assets/802f31c3-4d7a-4ee7-acb6-87ad6368d546" />

검색 전에 모델을 통해 질문을 다섯 종류(greeting, 봇 소개, 프로젝트 전체 소개, 구체 질문, 프로젝트와 무관)로 구분한다. greeting, 봇 소개, 무관은 정해진 안내문으로 바로 답하고, 프로젝트 전체 소개는 프로젝트 소개 문서로 답하며, 구체 질문만 다음 단계로 넘어간다.

구체 질문이 아닌 쪽으로 분류했어도 확률이 0.5보다 낮으면 구체 질문으로 처리한다. 정해진 안내문으로 잘못 막지 않으려는 규칙이다.

```text
확률 = 모델이 선택한 선택지 번호의 logprob (첫 토큰)
종류 = 확률이 가장 높은 선택지
if 종류 != 구체 질문 and 확률 < 0.5: 종류 = 구체 질문   # 안내문으로 잘못 막지 않으려고
```

### 2. 검색

질문에 query rewriting(코드에 가까운 검색어로 바꾸기)과 Query2doc(질문에 답하는 가상 문서 만들기)을 적용한 검색어로 BM25 index를 한 번 조회해 상위 10개 chunk를 찾는다.

### 3. intent 분류

<img width="1240" height="390" alt="image" src="https://github.com/user-attachments/assets/b6254572-8188-4acd-b697-a28a88b1ff6e" />

intent는 질문이 무엇을 묻는지를 나눈 종류다. 이력은 결정이 언제, 왜 바뀌었는지, 규칙은 업무 규칙이나 화면 동작, 코드는 구현 위치와 동작, DB는 저장된 실제 값을 묻는 질문이고, 모름은 프로젝트와 무관하거나 문서, 코드, DB 조회로도 답할 수 없는 질문이다.

모델이 질문과 검색 결과 10개(각 600자)를 보고 이 다섯 가지 중 하나를 선택한다. 확률이 기준보다 낮으면 intent를 정하지 못한 것으로 보고 any로 처리한다.

any는 이력과 같이 커밋도 검색하고, 충분한지 확인해서 어떤 종류의 evidence든 인정한다.

```text
확률 = 선택지 번호 첫 토큰의 logprob
if 확률을 얻지 못했거나 최대 확률 < 0.5: intent = any
else: intent = 확률이 가장 높은 선택지
```

### 4. intent별 추가 검색

<img width="1240" height="600" alt="image" src="https://github.com/user-attachments/assets/ac76a176-2740-41c8-b165-69c68ba5478f" />

intent가 이력이거나 any이면 커밋 기록에서 질문과 낱말이 겹치는 커밋을 최대 3개 추가로 찾는다. 질문에 "배포", "반영", "진행"이 들어 있으면 intent가 무엇이든 같은 검색을 한다.

intent가 DB이면 모델이 후보 테이블의 스키마를 보고 SQL을 작성해 실행하고, 그 결과를 evidence에 추가한다. 실패하면 사유를 알려 주고 최대 3번까지 다시 작성하게 한다.

결과가 0건이거나 값이 0 하나뿐이면 코드값과 NULL 처리를 확인하라고 알려 주고 한 번만 다시 작성하게 한다.

```text
if intent in (이력, any) or 질문에 (배포|반영|진행): 커밋 3개를 evidence에 추가한다
if intent == DB:
    후보 테이블 = 용어집이 가리키는 테이블 + 검색 결과 속 TB_ 이름 3개 + DB 구조 index 상위 6개
    최대 3번:
        sql = 모델(후보 테이블 스키마, 질문)
        결과 = 실행(sql)
        실패하면 사유를 알려 주고 다시 쓰게 한다
        0건이거나 값이 0 하나뿐이면 코드값과 NULL 처리를 확인하라고 알려 주고 한 번만 다시 쓰게 한다
```

### 5. evidence 선택

<img width="1240" height="390" alt="image" src="https://github.com/user-attachments/assets/0d302574-e04e-4812-89d5-79db81dc95a5" />

모델이 검색 결과 10개 중에서 답변에 쓸 evidence를 선택한다. 하나도 선택하지 않으면 상위 3개로 대신 채우지 않고 비워 둔다.

여기에 intent별 추가 검색 결과를 앞에 붙이고, 6,000 토큰까지만 답변 생성에 사용한다.

```text
선택 = 모델(질문, 검색 결과 10개)이 선택한 번호들
evidence = 추가 검색 결과 + 선택한 chunk
evidence = evidence를 앞에서부터 6,000 토큰까지만 남긴다
```

### 6. 충분한지 확인

모델 없이 코드로 판단한다. intent에 맞는 종류의 evidence가 하나라도 있으면 충분하다.

```text
필요한 종류 = { 이력: 문서 또는 커밋, 규칙: 문서 또는 코드, 코드: 코드,
                DB: 실행에 성공한 DB 결과, any: 아무 종류, 모름: 없음 }
충분 = evidence 중에 필요한 종류가 있다
```

모름은 필요한 종류가 없어 항상 부족으로 판단한다. 부족하면 다음 단계에서 별도의 evidence 부족 프롬프트로 답변을 쓴다.

### 7. 답변 생성

evidence에 번호를 붙여 모델에 보여 주고, 답변에 그 번호([1])를 달게 한다. 충분하지 않을 때는 evidence 부족 프롬프트를 쓴다.

### 8. citation verification

<img width="1240" height="610" alt="image" src="https://github.com/user-attachments/assets/f0a24a2a-b800-427a-b14d-6ee8839b367e" />

답변을 문장으로 나눠 문장마다 남길지 정한다. evidence가 문장을 뒷받침하는지는 모델이 "뒷받침한다"와 "아니다" 두 선택지 중 하나를 선택하게 해서 그 확률로 판단한다.

```text
for 문장 in 답변:
    if 없는 evidence를 가리키는 번호가 들어 있음: 삭제
    elif 인용이 없음: "저장소와 DB에 없다"는 취지의 문장만 남긴다
    elif 모델이 판단한 뒷받침 확률 >= 0.5: 남긴다
    else: 삭제
if 남은 문장이 없음:
    고정 응답 = evidence가 있으면 unverified, 없으면 not_found
```

### 9. post-processing

<img width="1240" height="470" alt="image" src="https://github.com/user-attachments/assets/426a953f-d4d1-4293-be5a-bd643e52fca2" />

모델이 쓴 답변에서 없는 evidence를 가리키는 번호는 본문에서 지우고, 남은 번호의 출처를 답변 아래에 붙인다. citation verification에서 모든 문장이 삭제돼 고정 응답(unverified)이 나가는 경우에는 남은 번호가 없으므로, 찾은 출처 목록을 적고 답변과 일치하는지 확인하지 못했다고 밝힌다.

모델 서버는 질문 분류, intent 분류, intent별 추가 검색, evidence 선택, 답변 생성, citation verification의 여섯 단계에서 호출되고, 나머지는 코드로 처리한다.

이러한 과정의 구성도와 시퀀스 다이어그램만 보면 괜찮아 보였지만 Slack에서 직접 질문을 해서 결과를 보니 기본 질문 5건 중 3건이 실패했다.

- "test"라고 입력하자 한참 뒤에 "리포지토리와 데이터베이스에는 해당 정보가 포함되어 있지 않습니다"라는 문장이 돌아왔다.
- 프로젝트가 무엇인지 물어도 근거를 하나도 찾지 못해 "없다"는 대답이 돌아왔다.
- "현재 진행현황이 어떻게돼?"는 한참 걸려 나온 답변은 다음과 같은 모양이었다.

> 다만, 12번 업무인 화면 개선은 테스트 대기 상태로 확인됩니다\[5\]. 또한 13번 업무는 다음 개선 때 함께 진행하기로 하여 개발 대기 중입니다\[5\]. 관련 코드에서는 상태값 출력 이슈가 해결된 것으로 보입니다\[1\]. 대시보드 조회 오류도 수정된 것으로 기록되어 있습니다\[3\].
>
> 근거: \[1\] commit:a1b2c3d4 \[3\] commit:e5f6a7b8 \[5\] 업무 상태 표 12행

지금 상태로는 운영할 수 없다고 판단했다. 

만들어진것은 현대의 AI가 답변하는 챗봇의 퀄리티라고 하기에는 많이 수준이 떨어지는 상태였고, 내가 원한 것은 AI 에이전트 봇이어서 agent를 중심으로 구조를 바꿔야겠다고 생각했다.

## agent 중심으로 다시 만든 구조

<img width="1880" height="700" alt="image" src="https://github.com/user-attachments/assets/4454a3e9-fd40-403b-92df-92cfa5b6979d" />

<img width="1400" height="1270" alt="image" src="https://github.com/user-attachments/assets/9b51994e-4aa7-48a6-a912-ec2e52eab4f3" />

새롭게 구성한 봇은 질문이 들어오면 prefetch(agent가 시작하기 전에 질문에 맞는 자료를 미리 검색)로 evidence를 먼저 모으고, agent loop(모델이 tool을 선택해 호출하는 일의 반복)에서 답변을 만들고, post-processing으로 Slack에 올릴 수 있는 글로 다듬는다. tool은 검색, 파일 읽기, DB 조회 같은 기능이고, repository와 DB를 읽는다.

질문은 Slack 멘션이 오면 '찾는 중' 이라는 메시지를 먼저 응답하고 작업을 큐에 넣는 데서 시작한다. worker thread가 질문을 꺼내 같은 스레드의 최근 메시지를 읽고, prefetch의 검색 결과와 함께 모델 서버에 보내며, tool을 쓰는 반복(최대 20회)이 끝나 최종 답변이 나오면 post-processing 뒤에 '찾는 중' 메시지를 답변으로 바꾼다.

앞에서 실패한 것과 같은 질문을 현재 구조에 넣으면 아래와 같이 답변한다. 

- 프로젝트가 무엇인지 물으면 "없다" 대신 프로젝트의 용도와 약어의 뜻을 설명하고, 자세한 내용이 있는 문서가 어디인지 알려 준다.
- 스레드에서 앞 대화를 묻는 질문은 앞에서 나눈 대화를 읽고 "방금 질문하신 …에 대한 답이었어요"라며 이어 간다.
- 진행현황은 업무 번호를 나열하지 않고 전체 규모, 남은 일, 주의할 점으로 나눠서 보여 준다.

> 전체 업무는 40건이고, 과제 표 기준으로 완료 22건, 남음 8건, 상태 확인 대기 10건이에요.
>
> 남은 일은 목록 엑셀 다운로드와 검색조건 필터, 입력 validation 오류 두 건이에요.
>
> 주의할 점은 완료 22건 중 9건이 아직 배포 전이라는 거예요.

단계별로 풀어보자면 다음과 같다.

## 수신과 큐

<img width="1640" height="480" alt="image" src="https://github.com/user-attachments/assets/970ca75c-5a6e-4874-a220-badb29ab29c6" />

멘션 이벤트가 오면 봇은 멘션인지, allowlist(허용한 사용자 목록)에 있는지, 채널에 프로젝트가 연결됐는지 확인한다. 같은 이벤트가 다시 온 경우와, 사용자별로 대기 중이거나 처리 중인 질문이 2개 있는 경우에는 질문을 받지 않는다.

통과하면 Slack에 '찾는 중' 메시지를 먼저 올리고 질문을 큐에 넣고, worker thread 2개가 큐에서 하나씩 꺼내 처리한다.

```
큐 = Queue()
pending = {}                            # 사용자별로 대기와 처리 중인 질문 수

# 봇이 시작할 때
멘션 이벤트가 오면 receive를 부르도록 Slack에 등록한다
thread 2개로 worker를 띄운다

def receive(event):                     # 이벤트 리스너: 이벤트가 올 때마다 Slack이 부른다
    for 확인 in [멘션, 중복, 허용 사용자, 프로젝트 연결, 대기 상한]:
        if 확인을 통과하지 못하면:
            무시하거나 본인에게만 보이는 안내를 보내고 끝낸다

    pending[사용자] += 1
    '찾는 중' 메시지를 올리고 큐.put(job)

def worker():                           # consumer: 시작할 때부터 2개가 떠 있다
    while True:
        job = 큐.take()                 # 큐가 비어 있으면 질문이 들어올 때까지 기다린다
        try:
            질문을 처리한다
        finally:
            pending[job.사용자] -= 1    # receive가 올린 수를 처리가 끝나면 내린다
```

## thread context

질문이 Slack 스레드 안에 있으면 worker가 thread context(스레드의 앞 대화)로 최근 메시지 6개를 각 1,500자까지 읽어 질문 앞에 붙인다.

## prefetch

agent가 시작하기 전에 prefetch가 질문에 맞는 경로(문서, 이력, 코드, DB 중 어디를 검색할지)를 정하고, 그 경로에서 evidence를 미리 모아 질문과 함께 agent에 넘긴다.

경로는 먼저 규칙(표 이름이나 파일 이름 같은 패턴)으로 정하고, 규칙에 해당하지 않으면 모델이 질문 종류(이력, 규칙, 코드, DB, 범위 밖)를 선택해 종류마다 정해 둔 경로로 바꾼다.

모델이 종류를 확신하지 못하면 네 경로를 모두 쓰고, 질문에 "몇 건" 같은 수량 낱말이 있으면 DB 경로를 추가한다.

<img width="1640" height="560" alt="image" src="https://github.com/user-attachments/assets/55cb0b3d-f178-4377-8eb6-b7891c47fcb0" />

## repository index와 검색

<img width="1640" height="680" alt="image" src="https://github.com/user-attachments/assets/714802b0-555a-4fdf-83a7-6e453e80c9e2" />

### commit 고정

검색은 repository index에서 한다. repository는 latest version이 아니라 특정 version을 고정해서 읽는다.

index를 만든 version과 agent가 파일을 읽고 grep하는 version이 같아야 검색 결과의 줄 번호가 실제 파일과 일치한다.

그리고 신규 version에는 secret이 들어올 수 있어서, 점검을 통과한 version만 적용한다. 대신 답변이 최신 파일과 다를 수 있다.

### index 만들기

봇은 repository의 문서(md), 코드(java, js, html, xml), 커밋 기록을 색인한다.

index는 BM25를 사용하고 한글은 Kiwi 형태소 분석과 bigram(두 글자씩 자르기)을 함께 쓴다.  
질문에 한국어와 영문 식별자, 테이블 이름이 섞여 나와서 영문 식별자는 원래 형태와 camelCase, 밑줄(_)로 나눈 조각을 모두 색인한다.

### 갱신

갱신할 때 주의할 점은 secret 노출이다. 그래서 변경량이 기준을 넘거나 secret 파일이 바뀌면 새 index 후보를 자동으로 만들고, 점검 결과를 보고 사람이 승인하면 교체한다.

### 검색 개선

검색은 BM25 하나로 한다. 

사용자는 "프로젝트명 약어"처럼 업무 용어로 묻지만 코드에는 영문 컬럼 이름만 있어서, 키워드 검색으로는 이 둘을 이을 수 없다.

그래서 검색 전에 모델이 질문을 코드에 가까운 검색어로 바꾸고, 화면(UI)과 연결된 코드 식별자를 검색어에 넣게 한다(query rewriting).

같은 질문에 답하는 문서도 소스 코드 주석에서 가져온 것처럼 가상으로 작성하게 한다(Query2doc).

<img width="1640" height="560" alt="image" src="https://github.com/user-attachments/assets/14d91e4d-8b40-4538-be84-f132e1ce9bcb" />

예를 들어 사람이 자연어로 한 질문은 아래와 같다.

> 프로젝트 등록할 때 프로젝트명(약어)을 꼭 넣어야 하나요? 언제 그렇게 정했고 어디가 바뀌었나요?

query rewriting은 이 질문을 검색어 한 줄로 바꾼다.

> 프로젝트등록 화면 프로젝트명 약어 필수입력 검증 로직 변경 이력 Spring MyBatis table project wbs column project\_name code validation

Query2doc은 질문에 답하는 가상 문서를 작성한다(일부).

> 프로젝트 등록 시 '프로젝트명(약어)' 필드는 필수 입력 항목입니다. … 2023년 시스템 통합 개편 당시 도입되었으며, 기존 MyBatis 매퍼에서 NOT NULL 제약이 적용된 DB 스키마 변경과 함께 … Thymeleaf 폼 검증 로직과 JavaScript 클라이언트 사이드 체크가 연동되어 있어 …

가상 문서의 내용은 사실이 아니다. 검색에 매퍼, validation처럼 코드와 가까운 단어를 쓰기 위한 것이다.

BM25에는 아래 글을 한 번에 넣는다. 

```
프로젝트 등록할 때 프로젝트명(약어)을 꼭 넣어야 하나요? 언제 그렇게 정했고 어디가 바뀌었나요?
프로젝트등록 화면 프로젝트명 약어 필수입력 검증 로직 변경 이력 Spring MyBatis ... validation
  (위 두 줄이 5번 반복된다)
프로젝트 등록 시 '프로젝트명(약어)' 필드는 필수 입력 항목입니다. ... 연동되어 있어 ...
```

BM25는 같은 낱말이 질의에 여러 번 나오면 그만큼 점수에 반영해서, 질문 낱말의 비중이 가상 문서의 낱말보다 커진다.

질문과 검색어를 5번 반복하는 횟수는 Query2doc 논문의 설정을 따랐다.

## SQL validator

DB는 읽기 전용 계정으로 접속하고, 모델이 작성한 SQL은 실행하기 전에 SQL validator가 검사한다. validator는 SELECT 한 문장만 허용하고 결과는 50행, 실행 시간은 20초, 실행 계획의 예상 비용은 10 미만으로 제한하며, 민감한 컬럼(secret, 개인정보, 이름, 사람 ID, 금액)은 거절한다.

<img width="1240" height="470" alt="image" src="https://github.com/user-attachments/assets/841203a7-96fa-4f98-af4f-7cca1cbaf26b" />

## agent loop와 tool

agent의 system prompt에는 봇 프롬프트(역할, 말투, 안전 규칙)와 repository에 있는 AI 작업 지침인 AGENTS.md, rule 파일 목록이 들어간다. 

agent는 prefetch가 모은 자료를 받아, 모델이 tool을 선택해 호출하는 일을 반복하며 자료를 더 모은다. tool은 8개로, 문서와 커밋과 DB 스키마를 찾는 search, search\_commits, search\_tables, 파일과 지침을 읽는 read\_file, read\_harness, 코드를 찾는 code\_grep, DB 값을 읽는 db\_query, 화면과 URL과 컨트롤러와 매퍼와 테이블의 연결(call graph)을 보는 trace\_map이다.

agent loop는 모델 호출과 tool 실행을 반복하며, tool 호출 없이 답변이 나오면 끝난다. tool 호출이 20회에 이르면 tool을 끄고 지금까지 모은 자료로 답하라고 안내해 한 번 더 호출한다.

처리 시간이 600초를 넘거나 답변이 잘리거나 컨텍스트가 넘치거나 연결 오류가 나면 어느 단계에서든 중단하고, 실패 안내가 답변으로 나간다.

<img width="1240" height="470" alt="image" src="https://github.com/user-attachments/assets/40b735b7-6232-442f-a1f7-c0add473544c" />

## post-processing

<img width="1640" height="380" alt="image" src="https://github.com/user-attachments/assets/4b4c783b-f276-47f0-a98a-5d4ae5d89b59" />

agent가 tool 없이 최종 응답을 생성하면 post-processing이 한자를 정리하고(한자가 섞였을 때만 모델 서버를 한 번 더 호출), 출처 표기를 지우고 실명을 닉네임으로 바꾸고, Slack 서식으로 변환하고, 주소를 코드 서식으로 감싸 링크로 열리지 않게 하고, 마지막으로 이스케이프를 한다.

이스케이프는 저장소 문서나 DB 값에 들어 있는 @channel 같은 알림과 가짜 링크가 Slack에서 글자로만 보이게 하는 처리이고, 앞선 처리가 만든 글에도 적용되도록 항상 마지막에 한다. 

## 모니터링

봇이 남기는 질문 로그와 생존 신호(heartbeat)를 1분마다 metric 파일로 만들고, Alloy가 그 파일을 읽어 Grafana로 보낸다.

대시보드는 맨 위 영역에서 서비스, Slack 연결, 처리 큐, 모델 서버, DB 연결, 최근 30분 오류를 보고 5초 안에 정상인지 이상인지, 30초 안에 어느 구성요소가 문제인지 판단한다.

가운데 영역에서 오늘 질문 수, 오류, 거절과 시간대별 질문 수를 보고 평소와 다른지 판단한다. 아래 영역에서 대기 시간, 처리 시간, 모델 호출 시간을 보고 원인이 대기인지 처리인지 모델 서버인지 구분한다.

<img width="1568" height="744" alt="image" src="https://github.com/user-attachments/assets/9e465ecb-f6d0-41b9-88bc-dbe688de6747" />

<img width="1568" height="744" alt="image" src="https://github.com/user-attachments/assets/e38cc093-4870-48bc-b716-523e81a28cb4" />
