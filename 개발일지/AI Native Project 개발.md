# AI Native Project

AI Native Project는 기존 제품을 모던한 기술 스택과 함께 AI Native + 개발자가 AI 없이도 개발이 가능하게 만드는 마이그레이션 프로젝트였다. 기존 제품은 노후한 프레임워크 때문에 확장성과 보안에도 문제가 있었기 때문에, 마이그레이션 하는 프로젝트는 모던한 기술 스택으로 만들었다.

이 repository에는 코드와 함께 하네스, 즉 AI가 읽는 문서와 AI가 준수해야하는 가드레일이 들어 있고, 개발자가 읽고 참고할 수 있는 문서로 나뉘어져있다. AI Native Project에서는 구현과 테스트, PR 작성은 AI가 진행하고 사람은 의사결정과 설계, 그리고 프로젝트를 진행하면서 발견되는 문제에 대해서 하네스를 정교화하고 보강한다.

이 글은 먼저 마이그레이션한 repository가 어떤 구조이고 무엇이 지켜지는지 설명하고, 이어서 하네스가 없던 기존 프로젝트를 같은 방식으로 변환한 과정을 자료 수집부터 하네스 구축과 갱신까지 순서대로 작성했다.

## AI Native repository

### repository 구조

<img width="1000" height="872" alt="image" src="https://github.com/user-attachments/assets/aa77fb77-01f3-417f-b814-1c1bb581fb8e" />

### 개발 생애주기

요구사항은 업무 시스템에 티켓이 등록되면서 시작된다. 개발자가 요청을 접수하면 AI가 티켓을 등록하고 요구사항 폴더와 문서를 만드는데, 요구사항이 애매한 경우에는 AI가 인터뷰를 통해 의도와 목적을 구체화한다.

<img width="1240" height="475" alt="image" src="https://github.com/user-attachments/assets/ac6c68b4-aa94-46ff-aac7-39152ce158ca" />

#### PR

PR 본문은 상단에 결론을 작성하는데, 결론만 읽고 판단할 수 있게 달라지는 것과 검증 과정, 리뷰어가 확인할 것을 작성하고, 목적과 배경, 관련 근거, 변경 내용, 구현 방식, 주요 변경 사항, 영향 범위가 작성된다.  
이 PR은 리뷰어가 읽는것도 목적이지만 AI가 참고할 수 있는 맥락으로도 활용된다.
<img width="1240" height="740" alt="image" src="https://github.com/user-attachments/assets/d50d43e4-1afe-458b-8641-03db2f861328" />
  
## 기존 프로젝트를 AI Native Repository로 전환하기

레거시 프로젝트에는 AI가 참고할 수 있는 문서나 자료같은것들이 없다보니 처음에는 사내에 흩어진 자료와 외부 공개 자료를 조사했다.

### 내부 자료 수집

먼저 사내 위키, Repository의 PR과 커밋, 이슈, weekly 처럼 내부 시스템에서 관련이 있는 자료를 하나로 모아서 마크다운 파일로 변환한 knowledge base를 만들었다.

이 knowledge base는 하네스 지식 문서의 재료이자 문서에 없는 규칙(암묵지)을 구체화 할때 활용한다.
<img width="1240" height="280" alt="image" src="https://github.com/user-attachments/assets/a4a64cd1-3004-4384-b35d-55981098052b" />

### 외부 자료 조사

이후 프로젝트와 관련된 조사 대상을 다섯 범위로 나누고, 각 범위를 일반 지식 항목과 업무 구조 항목의 관점에서 조사한다.  
<img width="1240" height="330" alt="image" src="https://github.com/user-attachments/assets/5f425a85-c1ec-4dc4-b9a4-4b027365a019" />

### 하네스 구축

프로젝트의 하네스는 knowledge base, 외부 조사 결과, 소스 코드, DB 스키마를 합성해서 만든다. FE부터 DB 테이블까지 이은 call graph를 생성하고, 용어 사전과 업무 규칙은 knowledge base와 외부 조사 결과를 바탕으로 생성한다.

<img width="1240" height="480" alt="image" src="https://github.com/user-attachments/assets/2d771000-41e2-4271-aed6-20386039e433" />

#### 갱신

코드가 수정되었을때 call graph와 어긋나면 훅이 잡아주는데, PR에서 변경한 코드와 함께 문서를 자동 갱신한다. 

개발 중 추가되거나 수정된 업무 지식은 후보로 기록되고, 지식 문서에 반영한다.

<img width="1240" height="414" alt="image" src="https://github.com/user-attachments/assets/a72ad86e-0240-45b7-b13c-a39c98045a88" />

#### self-improve

self-improve 장치는 각자 개발자의 역량에 기대지 않고 시스템이 일관되게 암묵지를 보완하기 위한 장치이다.

프로젝트의 훅이 추가, 변경, revert와 개발자가 작성한 프롬프트를 바탕으로 수정된 지식 문서를 후보로 기록하고, 커밋 직전에 후보를 요약해 기록을 생성하며 PR에 포함되어 병합한다.  
<img width="1240" height="200" alt="image" src="https://github.com/user-attachments/assets/250fcc35-2c10-49b1-a383-eb59f36959cb" />
