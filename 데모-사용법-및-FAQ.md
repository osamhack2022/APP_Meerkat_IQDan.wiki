# 미어캣 데모 사용법
1. [다음 링크](https://expo.dev/artifacts/eas/rpmzr8YnBXg1fPUQ6tuySg.apk)에서 데모 apk를 다운받습니다. [링크](https://expo.dev/artifacts/eas/rpmzr8YnBXg1fPUQ6tuySg.apk)
2. 앱을 실행하고 회원가입을 합니다.
3. 전우 목록 페이지에서 친구 추가를 합니다.
4. 새로운 채팅방을 개설합니다.
5. 채팅을 즐겨주세요.

## 유의점
- 앱에서 로그아웃 시 채팅방 목록, 주고받았던 메시지 목록, 보안키가 **전부** 사라집니다. 다른 기기에서 로그인했거나, 로그아웃 후 다시 로그인했다면 **반드시 보안키 생성**을 해주세요.
- 채팅방 나가기, 새로운 유저 초대, 채팅방 삭제는 미구현 상태이니 문제 발생시 새로운 채팅방을 개설해주세요.
- 백엔드 데모 서버는 2022년 12월 10일 정도까지 열어둘 예정입니다.
- 데모앱에는 2차 비밀번호 기능은 존재하지만 AES 로컬 암호화는 아직 구현중입니다.
<br>

# FAQ
## 군인이 아닌 경우 회원가입 시 군번과 소속은 어떤 값을 입력해야 하나요?
현재 미어캣은 군 내부 DB와 연결되어 있지 않기 때문에 군번과 소속은 문자열 입력을 받고 있습니다. 따라서 군번과 소속은 **적당한 값**을 입력해 주세요.

예를 들어 군번은 *12345678*, 소속은 *육군본부*로 입력하시면 됩니다.

다만, 기존 사용자의 값과 **중복되지 않은 값**이어야 합니다. 

<br>

## 메시지가 보내지지 않아요 & 채팅방에 있는 메시지가 보이지 않아요
아래와 같이 `메시지 암호화에 실패했습니다` 또는 `새로운 메시지 복호화에 실패했습니다` 오류가 나는 경우 **보안키 문제**일 확률이 높습니다. 미어캣은 종단간 암호화를 사용하고 있기 때문에 보안키가 없다면 메시지 발송도, 수신도 작동하지 않습니다. 설정 페이지에서 **새로운 보안키를 생성**해 주세요.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/FAQ/1-message-send-error.jpg" width=250>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/FAQ/2-message-receive-error.jpg" width=250>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/FAQ/3-reissue-security-key.jpg" width=250>|
|:-:|:-:|:-:|
|메시지 전송 오류|메시지 수신 오류|보안키 재발급|

<br>

## 채팅방이 개설되지 않아요
아래와 같이 `채팅방 개설에 실패했습니다` 오류가 나는 경우 **보안키 문제**입니다. 미어캣은 종단간 암호화를 사용하고 있기 때문에, 채팅 참가자들의 보안키가 없다면 채팅방이 생성되지 않습니다. 해당 멤버에게 **새로운 보안키를 발급해 달라고 요청**하세요.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/FAQ/4-create-chatroom-error.jpg?raw=true" width=250>|
|:-:|
|채팅방 개설 오류|