## 읽기 전에

비대칭키 암호화(public, private key), 대칭키 암호화(shared key)에 대해 알고 있어야 합니다.

![](https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/encrypt1.png?raw=true)
![](https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/encrypt2.png?raw=true)
![](https://github.com/osamhack2022/APP_Meerkat_IQDan/blob/main/.images/encrypt3.png?raw=true)

## 1:1의 경우

1:1 e2ee의 경우 비대칭키 암호화를 사용합니다.

먼저 사용자 A, B가 있을 때, 각각 public key, secret key를 생성한 후 public key를 교환합니다.

A가 B에게 메시지를 보낼 때는 B의 public key로 암호화해서 전송하고, B는 받은 암호문을 B의 private key로 복호화합니다.

(비대칭키 암호화 - public key로 암호화 된 것은 private key로 복호화 가능, 그 반대도 성립)



## n명인 경우 

n명인 경우 논의가 조금 필요합니다.

현재 생각하고 있는 방법은 다음과 같습니다.

방장 A가 shared key를 생성하고 참가하는 모든 사람들(B, C, ...)에 대해 1:1 비대칭키 암호화 방법로 shared secret key(암호화된 공유 키)를 전송합니다. (사람이 5명이라면 5번 전송해야 할 것입니다)

shared secret key를 받은 사람이 그 사람의 private key로 복호화하면, 이 shared key가 그룹 채팅의 key가 될 것입니다.

이후로 전송하는 모든 메시지는 shared key로 암호화하고, 받은 쪽에서도 shared key로 복호화하는 방식을 택할 수 있습니다.

그러나 이 방식은 처음 방을 생성할 때 overhead가 크다는 단점이 있고, 또 서버에서 public key를 잘 관리해야 하기도 합니다. 따라서 서버 DB에 public key를 저장할 때 암호화를 해야 할 것 같습니다.

**이외의 아이디어가 있다면 논의 부탁드립니다.**

### 현재 논의사항

1) private key / public key는 각각의 그룹마다 두는 게 맞을까? 아니면 기기마다?

그룹(채팅방마다 1개씩)마다 둔다면, 휴대폰이 꺼진 경우 public / private key를 받아오지 못함. 앱 초기 설정 시 기기마다 public key 1개씩을 할당하고, 서버 DB에서는 {사용자 ID, public key}로 관리할 것 같음.


## 참고자료

[ios-security](http://css.csail.mit.edu/6.858/2022/readings/ios-security-may19.pdf) 60p에서 알 수 있듯 IOS에서는 public key를 서버에 올리고, 메시지를 보낼 때 보낼 대상의 public key로 암호화해서 전송합니다.

이 방법 이외에도 텔레그램에서 사용하고 있는 디피-헬만 알고리즘 (shared key를 안전하게 전달하는 방법)도 있습니다. 그러나 이 경우 man in the middle(간단하게 스니핑이라고 생각하면 됩니다)에 취약합니다.

[whatsapp-security](https://stackoverflow.com/questions/36444135/end-to-end-encryption-with-several-recipients)

[diffie-hellman algorithm wikipedia](http://wiki.hash.kr/index.php/%EB%94%94%ED%94%BC-%ED%97%AC%EB%A7%8C)

[diffie-hellman algorithm for multiple people](https://crypto.stackexchange.com/questions/1025/can-one-generalize-the-diffie-hellman-key-exchange-to-three-or-more-parties)