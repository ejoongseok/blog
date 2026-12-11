# Software Factory

8월 말부터 AI Native로 신규 사업 시스템을 만드는 software factory를 만들고 있다. 산출물에는 코드와 함께 그 사업의 요구를 반영한 rules, skills, agents가 포함되고 AI Native로 개발할 수 있는 하네스가 만들어진다.(+ AI 없이도 사람이 직접 개발 및 운영이 가능한 구조로)

프로젝트의 목표는 완전한 자동화가 아니라 반복적이고 비생산적인 일을 없애서 고객의 문제 해결에 집중하는 것이다.

## pipeline

software factory는 업종과 SEED를 parameter로 받는 제품이다. SEED는 새 프로젝트를 시작할 때 베이스가 되는 필수 공통 기능들이 들어있는 snapshot repository이다.

software factory는 고객을 만나기 전부터 납품까지 프로젝트의 전체 라이프 사이클에 관여한다. 

고객을 만나기 전의 업종 조사와 접촉 준비에서 시작해 intake, parse와 analysis, PRD, SRS, TODO, create와 review, 납품 순서로 이어지고, 각 단계가 통과했는지는 테스트 결과, code, 가드레일으로 판단한다. PRD가 생성된 뒤에는 고객에게 보여 줄 demo가 생성된다.  
<img width="1640" height="740" alt="image" src="https://github.com/user-attachments/assets/09163e74-d71c-4196-8cc1-0eb8cfe010fa" />

단계별 skill과 도구, gate 규칙, 계약 문서를 묶어 코어라고 부르고, 코어는 SEED와 업종이 바뀌어도 활용할 수 있고 결과물은 SEED의 품질에 의존하지 않게 설계했다.

<img width="1240" height="280" alt="image" src="https://github.com/user-attachments/assets/c039e05c-0f2b-45e3-9441-83f80795f122" />

### 업종 조사와 접촉 준비

<img width="1240" height="470" alt="image" src="https://github.com/user-attachments/assets/8d5ef488-0c16-4ab9-8c23-51f6145cfdfc" />

factory는 고객을 만나기 전부터 활용되며 고객이 새로운 업종이면 해당 업계를 outside-in으로 조사한다.

조사는 범용, 산업군, 업종, 고객 네 가지로 나뉘고, 각 레이어에서 표준, 지식, 관례와 관행, 전문가 관점, 특징과 특성, 프로세스, 용어를 조사하면서 best-practice도 함께 조사한다.

<img width="1240" height="320" alt="image" src="https://github.com/user-attachments/assets/aa4d49e1-e18d-45c7-aaec-cfe62ae84b62" />

이 단계에서는 컨설턴트가 고객을 만나기 전에 도움이 될만한 정보와 함께 고객의 진짜 문제를 해결하기 위해 필요한 질문을 생성한다.

### intake

<img width="1240" height="450" alt="image" src="https://github.com/user-attachments/assets/48872d6c-286c-437c-93e9-3dfd85c9eb4b" />

intake는 고객 원천 자료(요구 문서, 회의록, 지금 쓰는 업무 양식, 일하는 방식 등)를 고치지 않고 raw 폴더에 두고, 자료마다 출처를 `_intake.md`에 적는다.

```text
raw/{파일}                  받은 곳(origin_repo, origin_ref, origin_path), 받은 날, 반출 제한(handling)
raw/_intake.md              파일별 sha256과 위 내용을 한곳에 모은 목록
parsed, analysis, PRD ...   frontmatter에 source_handling을 원본 그대로 옮겨 적는다
```

### parse

<img width="1240" height="510" alt="image" src="https://github.com/user-attachments/assets/1b7d527f-64dd-4f7e-b920-957d5faccca5" />

parse는 raw 파일을 마크다운으로 변환하는 단계다.

변환이 끝나면 표와 서식이 중요한 문서(xlsx, pdf, 스캔)는 원본을 이미지로도 저장해 두고, 변환된 md와 이미지를 대조해서 파일마다 정확도 등급(완전, 부분, 왜곡 의심)을 매긴다. 

### analysis

<img width="1240" height="370" alt="image" src="https://github.com/user-attachments/assets/d0cf0d3c-4523-4a67-86d8-a1568582b89a" />

analysis는 문서를 분석해서 요구사항과 메뉴 및 기능 후보를 뽑고, 고객의 결정을 받아야하는 질문을 생성하는 단계다. 

컨설턴트가 질문 사항을 고객에게 보내 회신을 받으면서 결정이 구체화 될 때까지 질문과 회신을 반복한다.

### PRD

<img width="1240" height="630" alt="image" src="https://github.com/user-attachments/assets/49217aed-d825-41fd-8015-5d01b1c23bb4" />

PRD(제품 요구 문서)는 분석 단계를 거쳐 스펙을 확정해가는 단계다. 문제 정의와 성공 기준, 사용자 시나리오별로 요구(REQ), 화면(SCR), 결정(DEC) 문서를 생성한다.

화면마다 대표 과업을 끝내는 데 필요한 클릭과 입력 수를 점수로 설정하고, 시나리오마다 실무에서 작업하던 단계보다 줄었는지 확인하고, 줄지 않았으면 시스템으로 개선할 부분을 다시 찾는다. UI/UX는 그 화면을 보는 목적(검색, 비교, 관제)과 데이터 규모에 맞는 것으로 결정한다.

문제와 해법이 적절한지, 성공 기준을 검증할 수 있는지, 시나리오가 현행보다 쉬워졌는지 같은 항목을 점검한 뒤, PRD를 승인해야 다음 단계로 넘어간다.

### SRS

<img width="740" height="380" alt="image" src="https://github.com/user-attachments/assets/a2d86719-d58f-4aa3-8785-b8e99f657ab5" />

SRS(개발 명세)는 PRD를 구현에 필요한 정보들을 추가한 문서이다.

화면마다 상태 표시, 접근 권한, 화면 형태(목록, 입력 폼 등)별 필수 조작, 실수의 결과가 치명적인 화면의 안전장치를 나열하고 검사한다.

### TODO

<img width="1240" height="240" alt="image" src="https://github.com/user-attachments/assets/91496a0f-1567-4ee4-bec4-6d93d981c002" />

TODO는 SRS를 작업 목록과 통과 조건으로 나눈다. 

### create

<img width="1240" height="275" alt="image" src="https://github.com/user-attachments/assets/6ae901e0-2745-4498-b724-907b4de939bc" />

create는 PRD, SRS, TODO를 바탕으로 SEED를 요구사항에 맞게 구현한다. 

프로젝트가 생성되면 AI Native 개발이 가능하도록 하네스가 만들어지고, 프로젝트에 맞는 skill, 도메인 rule, agent, 프로젝트의 개요 및 지침과 함께 납품 후 운영에 필요한 문서를 생성한다.

### review

<img width="1240" height="540" alt="image" src="https://github.com/user-attachments/assets/fb5767e7-24a2-4c2a-9db7-607f94e1cb86" />

review는 구현 결과를 납품하는 입장에서 검증해 feedback을 발행하는 단계이며, 결과는 현상, 위치, 근거, 심각도(차단, 중대, 사소)로 판단한다.
