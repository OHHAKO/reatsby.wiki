 현재 gsheet에 있는 UserDietMenu sheet 내부의 데이터와 인스턴스 내부 DB동기화 작업을 진행합니다.  
User가 버튼을 누르는 등의 방식으로 api요청을 보낼 때마다 gsheet의 데이터를 가져온 후, ORM (Sequelize)을 거쳐 식단 정보를 동기화합니다. 
### 구조도 
---

```mermaid
  sequenceDiagram
  participant user as User
  participant api as NextJS API
  participant orm as ORM (Sequelize)
  participant goog as GSheet Wrapper
  
  user->>+api: 식단 동기화
  api->>+goog: 식단 정보 요청
  goog-->>-api: 식단 정보 배열
  api->>+orm: 식단 정보 동기화
  orm->>orm: 기존 데이터 DELETE
  orm->>orm: 새 데이터 INSERT
  orm-->>-api: 완료
  api-->>-user: 동기화 완료
```
