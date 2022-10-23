## WebSocket 이란?
WebSocket은 사용자의 브라우저와 서버 사이의 실시간 양방향 통신을 가능하게 하는 프로토콜입니다. 
HTTP 프로토콜은 데이터 수신이 끝나면 연결을 닫지만 웹 소켓은 연결을 유지하여 지속적으로 서버와 메시지를 주고 받을 수 있습니다.

## Socket.IO 란?
[Socket.IO](https://socket.io/)
Javascript에서 WebSocket API를 쉽게 다룰 수 있는 라이브러리입니다.
Node.js [서버용](https://www.npmjs.com/package/socket.io)과 브라우저나 모바일에서 돌아가는 [클라이언트용](https://www.npmjs.com/package/socket.io-client)이 있습니다.

### 예시)
**Server**
```js
import { Server } from "socket.io";

const io = new Server(3000); // 3000번 포트로 서버를 연다.

// 클라이언트가 접속하면 callback 호출
io.on("connection", (socket) => {
  // 클라이언트에게 메시지 전송
  socket.emit("ping");

  // 클라이언트로 부터 pong 이벤트를 받으면
  socket.on("pong", (msg) => {
    console.log(msg) // 아래의 클라이언트가 보낸 "hello" 출력
  });
});

```

**Client**
```js
import { io } from "socket.io-client";

const socket = io("ws://localhost:3000"); // local server에 3000번 포트로 접속

// 서버로 부터 ping 이벤트를 받으면 pong이벤트를 발생
socket.on("ping", () => {
  // pong이벤트에 data로 문자열 "hello"로 하여 메시지를 보냄
  socket.emit("pong", "hello"); 
});
```