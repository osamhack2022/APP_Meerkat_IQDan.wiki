해당 문서는 mermaid.js를 이용해 작성되었습니다.

[공식 문서](https://mermaid-js.github.io/mermaid/#/entityRelationshipDiagram)에서 mermaid.js 문법을 확인할 수 있으며, [Live Editor](https://mermaid-js.github.io/mermaid-live-editor)에서 렌더링 결과를 바로바로 확인할 수 있습니다.
```mermaid
erDiagram
    users{
        bigint user_id PK
        string uid "사용자 입력 ID"
        string password "비밀번호"
        string name "이름"
        string service_number "군번"
        Date enlistment_date "입대일"
        string affiliated_unit "소속 nullable"
        string military_rank "계급 nullable"
        string image "프로필 이미지 nullable"
    }
    friends{
        bigint user_id FK "master 사용자 ID"
        bigint friend_id FK "slave 사용자 ID"
    }
    participants{
        bigint user_id FK "사용자 PK"
        bigint chatroom_id FK "채팅방 PK"
    }
    chatrooms{
        bigint chatroom_id PK
        bigint creator_id FK "채팅방 생성 사용자 ID"
        string name "채팅방 이름 nullable"
        enum type "채팅방 종류(비밀SECRET/기밀AIRTIGHT) default 비밀"
        datetime create_date "채팅방 생성 날짜 default now"
        datetime update_date "채팅방 수정 날짜 nullable"
    }
    notices{
        bigint notice_id PK
        bigint chatroom_id FK "채팅방 ID"
        string title "제목"
        string content "내용"
        datetime start_date "시작날짜 default now"
        datetime end_date "종료날짜 nullable"
        string category "카테고리 nullable"
    }
    messages{
        bigint message_id PK
        bigint chatroom_id FK "채팅방 ID"
        bigint user_id FK "보낸 사용자 ID"
        string content "메시지 내용"
        datetime send_time "보낸 시간 default now"
    }
    users }o--o{ friends : "has"
    users |o--o{ participants : "joins"
    participants }o--o| chatrooms : "has"
    chatrooms |o--o{ notices : "has"
    chatrooms |o--o{ messages : "has"
    users |o--o{ messages : "sends"
```

