<br>
  
<h1 align="center"> 지식 관리 시스템_Enadu </h1>
<br>
<div align="center">
<img src="https://github.com/user-attachments/assets/3f6df515-9e11-4b63-b4e1-c35d22176721" style="width: 60%;">
</div>

<br>

---
## 📚 Enadu 사이트 바로가기
---
<div style="text-align: center;">

### 📌Enadu Website <br>
https://www.enadu.kro.kr <br>
</div>

---
## 🎨 Enadu 서비스 소개
---
<img src= "https://github.com/user-attachments/assets/2a07b47d-e074-4821-b5ac-3b445c6a9f1a">

### 프로젝트 배경

 - 체계적인 지식 관리 서비스 <br>
 - Wiki + QnA + Blog 3가지 기능을 하나로 통합한 개발자 지식 공유 플랫폼<br>
   개발을 하다 보면 다양한 문제와 오류에 직면 하게 된다. 이 때 개발자들은 AI, 블로그 등등의 다양한 웹 서비스를 이용하지만, 각기 다른 사이트를 방문해야 하는 번거로움이 존재하곤 한다.<br>
  이러한 정보들을 하나의 사이트에서 관리 하여 개발자들이 효율적으로 문제를 해결하고 공유하며, 공유된 지식들을 체계적으로 관리하기위해 Enadu 서비스를 구축하였다.

### 주요기능

  - **1. WIKI**<br>
    유저들이 프로그래밍 언어별 정보, 최신 기술에 관한 지식을 자유롭게 공유하고, 이를 체계적으로 관리할 수 있는 서비스를 제공한다.
  - **2. QnA**<br>
    개발자들이 직면한 문제와 에러를 질문하고, 답변을 얻을 수 있는 서비스를 제공한다.
  - **3. ErrorArcive**<br>
    단순히 문제를 해결하는 것에 그치지 않고, 해결 과정을 블로그 형태로 정리하고, 공유한다.
    
    <br>

### 핵심 기능

#### 1. Search <br>
    <img width="617" alt="image" src="https://github.com/user-attachments/assets/fa399aaf-dbd0-4e43-8cf4-204a329442e1"> <br>
- 엘라스틱 서치는 역색인 방식으로, 키워드 기반으로 검색을 수행하여 검색을 매우 빠르게 할 수 있다 <br>
- 역색인 방식은 document들이 indexing되어 (text, documents)란 key, value 형태로 mapping 되는 방식이다 <br>
<img width="617" alt="image" src="https://github.com/user-attachments/assets/37483c40-01b4-48d7-81ae-552b3183a2fe"> <br>
- 기존의 db에서 logstash가 1분마다 데이터를 조회하고 elastic search에 저장한다 <br>
<br>

#### 2. Chat <br>
    <img width="613" alt="image" src="https://github.com/user-attachments/assets/4e3eb6f1-795a-4bab-980a-4607a6e54f50"> <br>
- Pub/Sub 구조 <br>
  - 서버 이중화로 인한 데이터 동기화 문제로 채팅에 외부 메시지 브로커를 추가하였다 <br>
  - 발행자가 메시지를 브로커에 보내면, 브로커가 이를 구독자에게 전달하는 비동기 패턴인 Pub/Sub 구조를 사용하였다 <br>
<img width="640" alt="image" src="https://github.com/user-attachments/assets/f17e3ba5-ea64-4a2a-871c-f67e29d6a32b"> <br>
- STOMP 프로토콜 <br>
  - 웹소켓 위에서 pub/sub 위에서 모델로 동작하는 문자 기반 메시징 프로토콜 <br>
<img width="640" alt="image" src="https://github.com/user-attachments/assets/68067bf5-fac9-438c-b25e-ecde5a4b5e18"> <br>
- 카프카 <br>
  - 메시지 브로커와 이벤트 스트리밍 플랫폼 모두 이벤트를 수신하고, 이것을 consumer에게 전달한다. <br>
  - 고가용성의 설계를 가진 애플리케이션을 위해 트래픽이 많고, 장애가 생겼을때 대응할 수 있는 포인트가 조금 더 명확한 Kafka를 사용하기로 결정하였다. <br>
<br>

#### 3. Aop <br>
<br>

#### 4. Batch <br>
    
<img width="550" alt="image" src="https://github.com/user-attachments/assets/bfbc66d3-7696-4339-9193-06d6870c2467"> <br>
- 외부 api로부터 가져온 데이터들을 데이터베이스에 저장하는 작업을 Spring Batch를 통해 구현하고, 해당 작업을 Kubernetes의 CronJob을 통해 주기적으로 설정한 일을 수행한다. <br>
- 스프링 배치는 작업할 때 청크 기반으로 데이터를 나누어 처리하기 때문에 데이터를 더 효율적으로 처리한다. <br>
  - 일간 랭킹 및 주간 랭킹 <br>
  - AI 답변 시스템 <br>
  - 미답변 질문 처리 시스템 <br>



