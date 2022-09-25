## Schema
Users
|column 이름|내용|
|---|---|
|id|PK|
|uid|사용자 id|
|service_number|군번|
|password|비밀번호|

Chatrooms
|column 이름|내용|
|---|---|
|id|PK|
|user_id|Users schema id|

Messages
|column 이름|내용|
|---|---|
|chatroom_id|채팅방 id|
|from|보낸 이|
|time|보낸시간|
|content|메시지 내용|

