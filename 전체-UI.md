# TODO:깨진 이미지 다시 git에 올리고, 반영하기 
## 이미지 비율 손대보고,  크기 동일하게 수정해서 보기. 이상하면, 넘기고 괜찮으면, 반영하기
# TODO:wiki에 있는 사진 전부 ppt에 있는 것으로 최신화하기
# TODO: 이상무에 UI 넣어주기.
통계 - 렌더링 결과 - 각 1페이지씩 4p

보고 - 렌더링 결과 - 보고 각 1페이지 - 2번째 보고 1페이지 4p
# TODO:redis scale out 방식 쓰기
# TODO: readme installation으로 바꾸기, 핵심기능 설명 바꾸기, 팀 소개 작성하기, 등등 다 손대기

<table align="center">
  <tr align="center">
    <td rowspan="1"><b>로딩 화면</b></td>
    <td colspan="2" align="left">
        * 앱 부팅 시 로딩 화면
    </td>
  </tr>
  <tr align="center">
    <td rowspan="1"><b>로그인/회원가입</b></td>
    <td colspan="2" align="left">
        * 로그인 <br/>
        * 회원가입
    </td>
  </tr>
  <tr align="center">
    <td colspan="1"><b>전우 관리</b></td>
    <td colspan="2" align="left">
        * 전우 목록 및 삭제 <br/>
        * 전우 추가
    </td>
  </tr>
  <tr align="center">
    <td rowspan="1"><b>대화방 관리</b></td>
    <td colspan="2" align="left">
        * 대화방 목록 <br/>
        * 대화방 생성 <br/>
        * 2차 비밀번호 <br/>
        * 읽지 않은 메시지 개수
    </td>
  </tr>
  <tr align="center">
    <td rowspan="6"><b>채팅</b></td>
        <tr>
            <td align="center">채팅</td>
            <td align="left">
                * 실시간 채팅 <br/>
                * 사이드바 <br/>
                * 읽지 않은 사람 목록
            </td>
        </tr>
        <tr>
            <td align="center">충성 템플릿</td>
            <td align="left">
                * 충성 템플릿
            </td>
        </tr>
        <tr>
            <td align="center">이상무 보고</td>
            <td align="left">
                * 이상무 생성 <br/>
                * 이상무 응답 확인 <br/>
                * 이상무 보고
            </td>
        </tr>
        <tr>
            <td align="center">명령 요약</td>
            <td align="left">
                * 명령 요약
            </td>
        </tr>
        <tr>
            <td align="center">메시지 유통기한</td>
            <td align="left">
                * 실시간 메시지 삭제
            </td>
        </tr>
  </tr>
  <tr align="center">
    <td rowspan="1"><b>사용자 정보 관리</b></td>
    <td colspan="2" align="left">
        * 사용자 정보 수정
    </td>
  </tr>
</table>

# UI 및 기능  상세
## 0. 로딩 화면
부팅 시 나타나는 화면입니다.

|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/0-logo/0-logo.png?raw=true" width=200>|
|:-:|
|로딩 페이지|

<br>

## 1. 로그인 및 회원가입
### 로그인 페이지
로그인 페이지입니다. ID 또는 패스워드를 틀릴 경우 오류를 출력합니다. 첫 로그인일 경우 보안키를 생성하고 서버에 등록합니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/1-login%26registration/1-init.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/1-login%26registration/2-wrongIDPW.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/1-login%26registration/6-first-login-key-generation.jpg?raw=true" width=200>|
|:-:|:-:|:-:|
|로그인 페이지|로그인 실패 시|로그인 성공 시|

### 회원가입 페이지
회원가입 페이지입니다. 입력한 아이디 또는 군번으로 가입한 사용자가 이미 있는 경우 회원가입에 실패합니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/1-login%26registration/3-registration.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/1-login%26registration/4-registration-success.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/1-login%26registration/5-registration-fail.png?raw=true" width=200>|
|:-:|:-:|:-:|
|회원가입 페이지|회원가입 성공 시|회원가입 실패 시|

<br>

## 2. 전우 관리
### 전우 목록 및 삭제
전우 목록 페이지입니다. 진급이나 전역을 앞두고 있는 전우 목록을 확인할 수 있습니다.

로딩 시에는 skeleton component를 출력하며, 전우를 클릭할 시 해당 전우의 상세 정보를 출력합니다. 상세 정보에서 전우 삭제를 클릭하면 해당 전우를 친구에서 삭제합니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/2-friend-list/2-friend-list.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/2-friend-list/1-loading.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/2-friend-list/3-friend-detail.png?raw=true" width=216>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/2-friend-list/4-friend-delete.jpg?raw=true" width=200>|
|:-:|:-:|:-:|:-:|
|전우 목록 페이지|로딩 시|전우 상세|전우 삭제|

### 전우 추가
전우 추가 페이지입니다. 보안을 위해 군번과 이름으로 검색하며, 둘 다 올바르게 입력되어야만 검색 결과가 나옵니다.

전우를 성공적으로 검색했다면 친구로 추가할 수 있습니다. 이미 친구인 전우라면 팝업으로 오류 메시지를 출력합니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/2-friend-list/5-friend-search.png?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/2-friend-list/6-friend-search-success.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/2-friend-list/7-friend-seach-fail.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/2-friend-list/8-friend-add-success.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/2-friend-list/9-friend-add-fail.jpg?raw=true" width=200>|
|:-:|:-:|:-:|:-:|:-:|
|전우 검색|전우 검색 성공 시|전우 검색 실패 시|친구추가 성공 시|친구추가 실패 시|

<br>

## 3. 대화방 관리
### 대화방 목록
대화방 목록 페이지입니다. 사용자가 속해있는 모든 대화방과 읽지 않은 메시지 개수, 최근 메시지의 시간을 출력합니다. 대화방이 하나도 없는 경우, 속한 채팅방이 없다는 내용을 출력합니다. 
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/3-chatroom-list/1-chatroom-list.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/3-chatroom-list/2-chatroom-list-empty.jpg?raw=true" width=200>|
|:-:|:-:|
|대화방 목록 페이지|대화방이 하나도 없는 경우|

### 대화방 생성
대화방 생성 페이지입니다. 이름, 메시지 삭제 타입 및 유통기한, 그리고 해당 채팅방에 들어올 전우를 선택합니다. 만약 전우 중 누군가가 보안키를 생성하지 않았다면 오류 메시지를 팝업으로 출력합니다.

유통기한이 지난 메시지들은 삭제 옵션에 따라 삭제됩니다. '서버에서 삭제' 옵션을 선택할 시 서버에서만 메시지를 삭제하고, 메시지를 수신한 기기에는 정보를 남깁니다. '지구상에서 삭제'옵션을 선택할 시 서버와 메시지를 수신한 모든 기기에서도 메시지를 삭제합니다.

|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/3-chatroom-list/3-create-chatroom.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/3-chatroom-list/4-create-chatroom-select.png?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/3-chatroom-list/5-create-chatroom-fail.jpg?raw=true" width=200>|
|:-:|:-:|:-:|
|대화방 생성 페이지|대화방 생성 옵션|피초대자의 보안키가 없는 경우|

### 2차 비밀번호
더 강력한 보안을 위해 채팅의 우측 상단에 있는 자물쇠를 눌러 해당 채팅방 진입 시 비밀번호를 설정할 수 있습니다.

2차 비밀번호가 걸린 채팅방은 일반 채팅방과 다른 색으로 표시되며, 우측 상단의 자물쇠가 채워집니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/3-chatroom-list/6-set-secondary-password.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/3-chatroom-list/7-secondary-passsword-chatroom.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/3-chatroom-list/8-input-secondary-password.jpg?raw=true" width=200>|
|:-:|:-:|:-:|
|2차 비밀번호 설정 페이지|2차 비밀번호가 걸린 모습|2차 비밀번호 입력|

### 읽지 않은 메시지 개수
채팅방 목록 페이지에서 다른 사용자가 메시지를 보낼 경우 실시간으로 읽지 않은 메시지 개수가 올라갑니다.

해당 채팅방에 들어가서 메시지를 확인할 경우 읽지 않은 메시지 개수를 0개로 초기화합니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/3-chatroom-list/9-realtime-chat-notification.gif?raw=true">|
|:-:|
|동작 화면|

<br>

## 채팅
### 실시간 채팅
다른 유저가 보낸 메시지를 실시간으로 확인할 수 있습니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/1-chat/1-realtime-chat.gif?raw=true">|
|:-:|
|실시간 채팅 동작 화면|

#### 사이드바 및 읽지 않은 전우 목록
사이드바를 이용해 해당 채팅방에 대한 정보과 채팅에 참여하고 있는 전우 목록을 볼 수 있습니다.

각 채팅에 있는 눈모양 아이콘을 클릭해 해당 메시지를 읽은 전우, 읽지 않은 전우 목록을 볼 수 있습니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/1-chat/2-sidebar.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/1-chat/3-unreads.jpg?raw=true" width=200>|
|:-:|:-:|
|채팅 사이드바|읽지 않은 전우 목록|

### 충성 템플릿
채팅 페이지에서 번개 아이콘을 클릭해 충성 템플릿을 열 수 있으며, 충성 템플릿을 이용해 반복되는 문구들을 저장하고 꺼내어 쓸 수 있습니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/2-template/1-template.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/2-template/2-opened-template.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/2-template/3-empty-template.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/2-template/4-apply-template.jpg?raw=true" width=200>|
|:-:|:-:|:-:|:-:|
|충성 템플릿 페이지|충성 템플릿 내용 보기|비어있을 경우|충성 템플릿 적용 시|

### 이상무 보고
#### 이상무 생성
지휘관은 채팅 페이지에서 확성기 아이콘을 클릭해 이상무 보고를 생성할 수 있습니다. 해당 기능을 이용해 지휘관은 채팅방에 참여하고 있는 사용자들의 보고를 받아볼 수 있습니다.

이상무 보고를 개설한 사용자는 '통계 확인' 버튼이, 나머지 사용자는 '보고하기' 버튼이 렌더링됩니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/3-allclear/1-create-allclear.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/3-allclear/2-view-allclear.jpg?raw=true" width=200>
|:-:|:-:|
|개설자가 본 이상무 보고|나머지가 본 이상무 보고|

#### 이상무 응답 확인
이상무 보고에서 '통계 확인'을 눌렀을 때 보이는 페이지입니다. 해당 채팅방 인원들의 보고 내용을 볼 수 있습니다.

보고의 종류는 `이상없음`, `특이사항 있음` 2종류가 있습니다. 추가적으로 해당 메시지를 읽지 않은 전우 목록도 확인할 수 있습니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/3-allclear/3-allclear-statistics-clear.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/3-allclear/4-allclear-statistics-problem.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/3-allclear/5-allclear-statistics-unreads.jpg?raw=true" width=200>|
|:-:|:-:|:-:|
|이상없음 응답 확인|특이사항 응답 확인|읽지 않은 전우 목록|

#### 이상무 보고
이상무 보고에서 '보고하기'를 눌렀을 때 보이는 페이지입니다. 해당 이상무 보고에 응답할 수 있습니다.

보고자는 보고의 종류를 선택할 수 있으며, 보고를 제출하지 않았을 경우에는 아래의 버튼이 '제출하기'로 출력됩니다.

보고가 정상적으로 제출되었을 경우 팝업으로 성공 메시지를 출력합니다.

보고를 이미 제출했던 경우에는 직전 제출한 보고내용이 렌더링되며, 아래의 버튼이 '수정하기'로 바뀝니다.

|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/3-allclear/6-first-allclear-report-clear.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/3-allclear/7-first-allclear-report-problem.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/3-allclear/8-allclear-report-success.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/3-allclear/9-second-allclear-report.jpg?raw=true" width=200>|
|:-:|:-:|:-:|:-:|
|이상없음 보고|특이사항 보고|제출 결과 팝업|보고 재제출 시|

### 명령 요약
채팅 페이지에서 핀 아이콘을 클릭해 최상급자의 메시지만 필터링할 수 있습니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/4-filtering/1-filtering.gif?raw=true">|
|:-:|
|명령 요약 동작 화면|

### 메시지 유통기한
채팅방 개설 시 메시지 삭제 옵션을 활성화했다면, 설정한 값에 따라 유통기한이 지난 메시지가 실시간으로 삭제됩니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/4-chat/5-realtime-message-deletion/1-realtime-message-deletetion.gif?raw=true">|
|:-:|
|실시간 메시지 삭제 동작 화면|

<br>

## 사용자 정보 관리
### 사용자 정보 수정
사용자 정보 수정 페이지입니다. 비밀번호 변경, 프로필 변경을 할 수 있습니다. 기기 분실, 또는 앱 재설치 등의 이슈로 보안키를 잃어버린 경우 보안키를 재발급받을 수 있습니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/5-setting/1-setting.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/5-setting/2-update-password.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/5-setting/3-update-profile.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/5-setting/4-update-security-key.jpg?raw=true" width=200>|
|:-:|:-:|:-:|:-:|
|사용자 정보 수정 페이지|비밀번호 변경 페이지|프로필 변경 페이지|보안키 재발급 시|