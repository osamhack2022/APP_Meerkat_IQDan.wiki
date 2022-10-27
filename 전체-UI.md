


# 이미지 크기 동일하게 수정 및 저장하기

# UI 및 기능  상세
## 0. 로딩 화면
로딩 시 나타나는 화면입니다.

|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/0-logo/0-logo.png?raw=true" width=200>|
|:-:|
|로딩 페이지|

## 1. 로그인 및 회원가입
### 로그인 페이지
로그인 페이지입니다. ID 또는 패스워드를 틀릴 경우 오류가 출력됩니다. 첫 로그인일 경우 보안키를 생성하고, 서버에 등록합니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/1-login%26registration/1-init.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/1-login%26registration/2-wrongIDPW.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/1-login%26registration/6-first-login-key-generation.jpg?raw=true" width=200>|
|:-:|:-:|:-:|
|로그인 페이지|로그인 실패 시|로그인 성공 시|

### 회원가입 페이지
회원가입 페이지입니다. 아이디 또는 군번이 기존 사용자와 중볼될 경우 회원가입에 실패합니다.
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/1-login%26registration/3-registration.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/1-login%26registration/4-registration-success.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/1-login%26registration/5-registration-fail.png?raw=true" width=200>|
|:-:|:-:|:-:|
|회원가입 페이지|회원가입 성공 시|회원가입 실패 시|


## 2. 전우 관리
### 전우 목록
전우 목록 페이지입니다. 진급이나 전역을 앞두고 있는 전우 목록을 확인할 수 있습니다. 로딩 시에는 skeleton component가 출력되며, 
|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/2-friend-list/2-friend-list.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/2-friend-list/1-loading.jpg?raw=true" width=200>|<img src="https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/wiki/ui/2-friend-list/3-friend-detail.png?raw=true" width=200>|
|:-:|:-:|:-:|
|전우 목록 페이지|로딩 시|전우 상세|