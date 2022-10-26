<img src="https://img.shields.io/static/v1?label=&message=GET&color=blue">
<img src="https://img.shields.io/static/v1?label=&message=POST&color=brightgreen">
<img src="https://img.shields.io/static/v1?label=&message=PUT&color=orange">
<img src="https://img.shields.io/static/v1?label=&message=DELETE&color=red">

<img src="https://img.shields.io/static/v1?label=&message=EMIT&color=brightgreen">
<img src="https://img.shields.io/static/v1?label=&message=ON&color=blue">

### template
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**example**
<details markdown="1">
<summary>Operational Summary</summary>

Operational description

#### Parameters
##### Path
|name|type|description|required|
|-|-|-|-|
|id|type|parameter description(optional)|Optional or Required|

##### Headers
|name|type|description|required|
|-|-|-|-|
|id|type|parameter description(optional)|Optional or Required|

##### Cookies
|name|type|description|required|
|-|-|-|-|
|id|type|parameter description(optional)|Optional or Required|

##### Body
|name|type|description|required|
|-|-|-|-|
|id|type|parameter description(optional)|Optional or Required|

#### Response
  <details markdown="1">
  <summary>200 OK : description</summary>

  ```
  {
      // Response
  }
  ```
  </details>

  <details markdown="1">
  <summary>201 Created: description</summary>

  ```
  {
      // Response
  }
  ```
  </details>

</details>
<br>





# auth
### 로그인
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=brightgreen" height=20> <br>
> code.seholee.com:8082/**auth/login**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Body
|name|type|description|required|
|-|-|-|-|
|uid|string|로그인 할 사용자의 아이디|**Required**|
|password|string|로그인 할 사용자의 비밀번호|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 로그인 된 경우</summary>

  ```
  {
      "data" : {
          "expiresIn": 3600,
          "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MTEsIm5hbWUiOiLsnbTshLjtmLjrobHsnbQiLCJzZXJ2aWNlTnVtYmVyIjoiMjItNzYwMDEwMTEiLCJpYXQiOjE2NjQ5NTUxNDgsImV4cCI6MTY2NDk1ODc0OH0.Ay5K2VE7Fu2okskO-9UCBatZcrZjS3f1FFBFgQwpXGY"
      },
      "message" : "login"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>


### 로그아웃
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**auth/logout**
<details markdown="1">
<summary>detail</summary>

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 로그아웃된 경우</summary>

  ```
  {
      "data" : {
          logOutUserData
      },
      "message" : "logout"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>

# messages
### 읽지 않은 메시지 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**message/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Path
|name|type|description|required|
|-|-|-|-|
|id|integer|채팅방 아이디|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 조회된 경우</summary>

  ```
  {
      "data" : [
          {
	        _id:  Int,	
			text:  String,
			sendTime:  DATE_TIME,
			deleteTime:  DATE_TIME,
			senderId:  Int,
			belongChatroomId: Int,},
...
      ],
      "message" : "get unread messages"
  }
  ```
  </details>


</details>
<br>

### 최근 읽은 메시지 갱신
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=brightgreen" height=20> <br>
> code.seholee.com:8082/**message/setRecentRead**
<details markdown="1">
<summary>detail</summary>


#### Parameters
##### Body
|name|type|description|required|
|-|-|-|-|
|chatroomId|integer|채팅방 아이디|**Required**|
|recentMessageId|integer|최근 메시지 아이디|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 조회된 경우</summary>

  ```
  {
      "message" : "success"
  }
  ```
  </details>


</details>
<br>

### 읽지 않은 사용자 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**message/unread**
<details markdown="1">
<summary>detail</summary>


#### Parameters
##### Body
|name|type|description|required|
|-|-|-|-|
|chatroomId|integer|채팅방 아이디|**Required**|
|recentMessageId|integer|최근 메시지 아이디|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 조회된 경우</summary>

  ```
  {
      "data" : [
          <User>,...
      ],
      "message" : "get unread peoples"
  }
  ```
  </details>
</details>
<br>


### 읽은 사용자 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**read**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Path
|name|type|description|required|
|-|-|-|-|
|chatroomId|integer|채팅방 아이디|**Required**|
|recentMessageId|integer|최근 메시지 아이디|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 조회된 경우</summary>

  ```
  {
      "data" : [
          <User>,...
      ],
      "message" : "get read peoples"
  }
  ```
  </details>


</details>
<br>


# users
### 사용자 생성
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=brightgreen" height=20> <br>
> code.seholee.com:8082/**users**
<details markdown="1">
<summary>detail</summary>

사용자 생성 api

#### Parameters

##### Body
|name|type|description|required|
|-|-|-|-|
|uid|String|아이디|**Required**|
|password|String|패스워드|**Required**|
|name|String|성명|**Required**|
|serviceNumber|String|군번|**Required**|
|enlistmentDate|String|입대일|**Required**|
|affiliatedUnit|String|전역일|**Required**|
|militaryRank|String|계급|**Required**|
|image|String|프로필 이미지 URL|**Not Required**|

#### Response
  <details markdown="1">
  <summary>201 Created : 성공적으로 친구 추가 된 경우</summary>

  ```
  {
      "message" : "created"
  }
  ```
  </details>

  <details markdown="1">
  <summary>400 Bad Request: 필수 필드가 없는 경우</summary>

  ```
  {
      "message" : "{JSON FEILD} is empty"
  }
  //ValidationError
  ```
  </details>


  <details markdown="1">
  <summary>409 Conflict: 이미 데이터가 존재할 경우 </summary>

  - 친구 id가 존재하지 않는 경우
  ```
  {
      "message" : "This uid ${userData.uid} already exists"
  }
  ```
  </details>

</details>
<br>

### 사용자 검색
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=brightgreen" height=20> <br>
> code.seholee.com:8082/**users**/**friends**
<details markdown="1">
<summary>detail</summary>

#### Parameters

##### Body
|name|type|description|required|
|-|-|-|-|
|name|String|성명|**Required**|
|serviceNumber|String|군번|**Required**|

#### Response
  <details markdown="1">
  <summary>200 OK : 성공적으로 친구 추가 된 경우</summary>

  ```
  {
      "data": <UserData>
      "message" : "findOne"
  }
  ```
  </details>

  <details markdown="1">
  <summary>400 Bad Request: 필수 필드가 없는 경우</summary>

  ```
  {
      "message" : "{JSON FEILD} is empty"
  }
  //ValidationError
  ```
  </details>


</details>
<br>



### 사용자 조회 by Id
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**users/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Path
|name|type|description|required|
|-|-|-|-|
|id|integer|조회할 사용자의 id|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 사용자를 조회한 경우</summary>

  ```
  {
      "data" : {
              {
                  userId: number,
                  uid: string,
                  name: string,
                  serviceNumber: string,
                  affiliatedUnit: string | null,
                  militaryRank: string | null,
                  image: string | null,
                  enlistmentDate: Date | null
              }
      },
      "message" : "findOne"
  }
  ```
  </details>

  <details markdown="1">
  <summary>400 Bad Request: 필수 필드가 없는 경우</summary>

  ```
  {
      "message" : "UserId is empty"
  }
  ValidationError
  ```
  </details>

  <details markdown="1">
  <summary>401 Unauthorized: 인증 토큰이 잘못된 경우</summary>

  ```
  {
      "message" : "Wrong authentication token"
  }
  ```
  </details>

  <details markdown="1">
  <summary>404 Not Found: 인증 토큰이 없는 경우</summary>

  ```
  {
      "message" : "Authentication token missing"
  }
  ```
  </details>

  <details markdown="1">
  <summary>409 Conflict: 사용자가 존재하지 않는 경우</summary>

  ```
  {
      "message" : "User doesn't exist"
  }
  ```
  </details>

</details>
<br>

### 내 정보 조회 
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**users/me**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 친구를 조회한 경우</summary>
  ```
  {
      "data" : {
              {
                  userId: number,
                  uid: string,
                  name: string,
                  serviceNumber: string,
                  affiliatedUnit: string | null,
                  militaryRank: string | null,
                  image: string | null,
                  enlistmentDate: Date | null
              }
      },
      "message" : "findOne"
  }
  ```
  </details>

  <details markdown="1">
  <summary>400 Bad Request: 사용자 정보가 없는 경우</summary>

  ```
  {
      "message" : "UserId is empty"
  }
  ValidationError
  ```
  </details>

  <details markdown="1">
  <summary>401 Unauthorized: 인증 토큰이 잘못된 경우</summary>

  ```
  {
      "message" : "Wrong authentication token"
  }
  ```
  </details>

  <details markdown="1">
  <summary>404 Not Found: 인증 토큰이 없는 경우</summary>

  ```
  {
      "message" : "Authentication token missing"
  }
  ```
  </details>

  <details markdown="1">
  <summary>409 Conflict: 사용자가 존재하지 않는 경우</summary>

  ```
  {
      "message" : "User doesn't exist"
  }
  ```
  </details>

</details>
<br>

### 사용자 정보 수정 
> <img src="https://img.shields.io/static/v1?label=&message=PUT&color=orange" height=20> <br>
> code.seholee.com:8082/**users/updateUserInfo**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Body
|name|type|description|required|
|-|-|-|-|
|userId|String|사용자 식별자|**Required**|
|uid|String|아이디|**Not Required**|
|password|String|패스워드|**Not Required**|
|name|String|성명|**Not Required**|
|serviceNumber|String|군번|**Not Required**|
|enlistmentDate|String|입대일|**Not Required**|
|affiliatedUnit|String|전역일|**Not Required**|
|militaryRank|String|계급|**Not Required**|
|image|String|프로필 이미지 URL|**Not Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 업데이트한 경우</summary>
  ```
  {
      "message" : "updated"
  }
  ```
  </details>

  <details markdown="1">
  <summary>400 Bad Request: 사용자 정보가 없는 경우</summary>

  ```
  {
      "message" : "UserId is empty"
  }
  ValidationError
  ```
  </details>

  <details markdown="1">
  <summary>401 Unauthorized: 인증 토큰이 잘못된 경우</summary>

  ```
  {
      "message" : "Wrong authentication token"
  }
  ```
  </details>

  <details markdown="1">
  <summary>404 Not Found: 인증 토큰이 없는 경우</summary>

  ```
  {
      "message" : "Authentication token missing"
  }
  ```
  </details>

  <details markdown="1">
  <summary>409 Conflict: 사용자가 존재하지 않는 경우</summary>

  ```
  {
      "message" : "User doesn't exist"
  }
  ```
  </details>

</details>
<br>

### 사용자 비밀번호 수정 
> <img src="https://img.shields.io/static/v1?label=&message=PUT&color=orange" height=20> <br>
>  code.seholee.com:8082/**users/updateUserPw**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Body
|name|type|description|required|
|-|-|-|-|
|currentPassword|String|현재 비밀번호|**Required**|
|password|String|수정된 비밀번호|**Required**|


#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 업데이트한 경우</summary>
  ```
  {
      "message" : "updated"
  }
  ```
  </details>

  <details markdown="1">
  <summary>400 Bad Request: 사용자 정보가 없는 경우</summary>

  ```
  {
      "message" : "UserId is empty"
  }
  ValidationError
  ```
  </details>

  <details markdown="1">
  <summary>401 Unauthorized: 인증 토큰이 잘못된 경우</summary>

  ```
  {
      "message" : "Wrong authentication token"
  }
  ```
  </details>

  <details markdown="1">
  <summary>404 Not Found: 인증 토큰이 없는 경우</summary>

  ```
  {
      "message" : "Authentication token missing"
  }
  ```
  </details>

  <details markdown="1">
  <summary>409 Conflict: 사용자가 존재하지 않는 경우</summary>

  ```
  {
      "message" : "User doesn't exist"
  }
  ```
  </details>

</details>
<br>


### 사용자 삭제
> <img src="https://img.shields.io/static/v1?label=&message=DELETE&color=red" height=20> <br>
> code.seholee.com:8082/**users/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Path
|name|type|description|required|
|-|-|-|-|
|id|integer|삭제할 사용자의 id|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 친구를 삭제한 경우</summary>

  ```
  {
      "data" : {
          "count": 1
      },
      "message" : "deleted"
  }
  ```
  </details>

  <details markdown="1">
  <summary>400 Bad Request: 요청에서 id가 없는 경우</summary>

  ```
  {
      "message" : "userID is empty"
  }
  ValidationError
  ```
  </details>

  <details markdown="1">
  <summary>401 Unauthorized: 인증 토큰이 잘못된 경우</summary>

  ```
  {
      "message" : "Wrong authentication token"
  }
  ```
  
  </details>

  <details markdown="1">
  <summary>404 Not Found: 인증 토큰이 없는 경우</summary>
  
  ```
  {
      "message" : "Authentication token missing"
  }
  ```
  
  </details>

  <details markdown="1">
  <summary>409 Conflict: 사용자가 존재하지 않는 경우</summary>
 
  - 사용자 id가 존재하지 않는 경우
  ```
  {
      "message" : "User doesn't existId"
  }
  ```
  </details>
</details>
<br>

### 퍼블릭 키 업데이트
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=brightgreen" height=20> <br>
>  code.seholee.com:8082/**users**/**publicKey**
<details markdown="1">
<summary>detail</summary>

#### Parameters

##### Body
|name|type|description|required|
|-|-|-|-|
|publicKey|String|퍼블릭키|**Required**|


#### Response
  <details markdown="1">
  <summary>200 OK : 성공적으로 퍼블릭키 추가 된 경우</summary>

  ```
  {
      "message" : "updated"
  }
  ```
  </details>

  <details markdown="1">
  <summary>400 Bad Request: 필수 필드가 없는 경우</summary>

  ```
  {
      "message" : "{JSON FEILD} is empty"
  }
  //ValidationError
  ```
  </details>
  <details markdown="1">
  <summary>409 Conflict: 사용자가 존재하지 않는 경우</summary>
 
  - 사용자 id가 존재하지 않는 경우
  ```
  {
      "message" : "User doesn't existId"
  }
  ```
  </details>


</details>
<br>
  

### 퍼블릭키 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
>  code.seholee.com:8082/**publicKey**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Path
|name|type|description|required|
|-|-|-|-|
|id|integer|조회할 사용자의 id|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 퍼블릭키를 조회한 경우</summary>

  ```
  {
      "data" : {
              "key":<publicKey>
      },
      "message" : "updated"
  }
  ```
  </details>

  <details markdown="1">
  <summary>400 Bad Request: 필수 필드가 없는 경우</summary>

  ```
  {
      "message" : "UserId is empty"
  }
  ValidationError
  ```
  </details>

  <details markdown="1">
  <summary>401 Unauthorized: 인증 토큰이 잘못된 경우</summary>

  ```
  {
      "message" : "Wrong authentication token"
  }
  ```
  </details>

  <details markdown="1">
  <summary>404 Not Found: 인증 토큰이 없는 경우</summary>

  ```
  {
      "message" : "Authentication token missing"
  }
  ```
  </details>
  <details markdown="1">
  <summary>409 Conflict: 사용자가 존재하지 않는 경우</summary>
 
  - 사용자 id가 존재하지 않는 경우
  ```
  {
      "message" : "User doesn't existId"
  }
  ```
  </details>


</details>
<br>



# friends
### 친구 추가
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=brightgreen" height=20> <br>
> code.seholee.com:8082/**friends**
<details markdown="1">
<summary>detail</summary>

현 사용자의 친구를 추가하는 기능

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Body
|name|type|description|required|
|-|-|-|-|
|followingId|integer|친구 추가 할 사용자의 userId|**Required**|

#### Response
  <details markdown="1">
  <summary>201 Created : 성공적으로 친구 추가 된 경우</summary>

  ```
  {
      "data" : {
          "followerId": "number",
          "followingId": "number"
      },
      "message" : "created"
  }
  ```
  </details>

  <details markdown="1">
  <summary>400 Bad Request: followingId가 없는 경우</summary>

  ```
  {
      "message" : "friendData is empty"
  }
  ValidationError
  ```
  </details>

  <details markdown="1">
  <summary>401 Unauthorized: 인증 토큰이 잘못된 경우</summary>

  ```
  {
      "message" : "Wrong authentication token"
  }
  ```
  </details>

  <details markdown="1">
  <summary>404 Not Found: 인증 토큰이 없는 경우</summary>

  ```
  {
      "message" : "Authentication token missing"
  }
  ```
  </details>

  <details markdown="1">
  <summary>409 Conflict: 친구 id가 존재하지 않거나, 이미 친구 관계인 경우</summary>

  - 친구 id가 존재하지 않는 경우
  ```
  {
      "message" : "This follower id ${friendData.followerId} not exists"
  }
  ```
  - 이미 친구관계인 경우
  ```
  {
      "message" : "This friend follwer-${friendData.followerId} and followind-${friendData.followerId} already exists"
  }
  ```
  </details>

</details>
<br>





### 친구 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**friends**
<details markdown="1">
<summary>detail</summary>

현 사용자의 친구를 조회하는 기능

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 친구를 조회한 경우</summary>

  ```
  {
      "data" : {
          [
              {
                  userId: number,
                  uid: string,
                  name: string,
                  serviceNumber: string,
                  affiliatedUnit: string | null,
                  militaryRank: string | null,
                  image: string | null,
                  enlistmentDate: Date | null
              },
              ...
          ]
      },
      "message" : "findFriends by userid ${userId}"
  }
  ```
  </details>

  <details markdown="1">
  <summary>400 Bad Request: 사용자 정보가 없는 경우</summary>

  ```
  {
      "message" : "UserId is empty"
  }
  ValidationError
  ```
  </details>

  <details markdown="1">
  <summary>401 Unauthorized: 인증 토큰이 잘못된 경우</summary>

  ```
  {
      "message" : "Wrong authentication token"
  }
  ```
  </details>

  <details markdown="1">
  <summary>404 Not Found: 인증 토큰이 없는 경우</summary>

  ```
  {
      "message" : "Authentication token missing"
  }
  ```
  </details>

  <details markdown="1">
  <summary>409 Conflict: 사용자가 존재하지 않는 경우</summary>

  ```
  {
      "message" : "User doesn't exist"
  }
  ```
  </details>

</details>
<br>





### 친구 삭제
> <img src="https://img.shields.io/static/v1?label=&message=DELETE&color=red" height=20> <br>
>  code.seholee.com:8082/**friends**
<details markdown="1">
<summary>detail</summary>

현 사용자의 친구를 삭제하는 기능

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Body
|name|type|description|required|
|-|-|-|-|
|followingId|integer|친구 추가 할 사용자의 userId|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 친구를 삭제한 경우</summary>

  ```
  {
      "data" : {
          "count": 1
      },
      "message" : "deleted"
  }
  ```
  </details>

  <details markdown="1">
  <summary>400 Bad Request: 요청에서 followingId가 없는 경우</summary>

  ```
  {
      "message" : "friendData is empty"
  }
  ValidationError
  ```
  </details>

  <details markdown="1">
  <summary>401 Unauthorized: 인증 토큰이 잘못된 경우</summary>

  ```
  {
      "message" : "Wrong authentication token"
  }
  ```
  </details>

  <details markdown="1">
  <summary>404 Not Found: 인증 토큰이 없는 경우</summary>
  ```
  {
      "message" : "Authentication token missing"
  }
  ```
  </details>

  <details markdown="1">
  <summary>409 Conflict: 사용자가 존재하지 않는 경우</summary>
  - 친구가 존재하지 않는 경우
  ```
  {
      "message" : "Friends doesn't exist"
  }
  - 사용자 id가 존재하지 않는 경우
  ```
  {
      "message" : "User doesn't existId"
  }
  ```
  </details>

</details>
<br>

# allclear (이상무)
### allclear 생성
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=brightgreen" height=20> <br>
>  code.seholee.com:8082/**allclear/create**
<details markdown="1">
<summary>detail</summary>

parameter로 받은 메시지를 [이상무 보고allclear]로 만들어줌.

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Body
|name|type|description|required|
|-|-|-|-|
|messageId|integer|allclear로 만들 message id|**Required**|

#### Response
  <details markdown="1">
  <summary>201 Created: message를 allclear로 만드는 데 성공한 경우</summary>

  ```
  {
    "message": "success"
  }
  ```
  </details>

  <details markdown="1">
  <summary>409 Conflict: 이미 allclear가 만들어진 message를 또 allclear로 만들려고 시도하는 경우</summary>

  ```
  {
    "message": "All clear already exist."
  }
  ```
  </details>

</details>
<br>





### allclear 응답 전체 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
>  code.seholee.com:8082/**allclear/response/all/{messageId}**
<details markdown="1">
<summary>detail</summary>

path parameter로 받은 메시지 id에 해당하는 allclear 응답 전체를 사용자와 함께 리턴함.

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Path
|name|type|description|required|
|-|-|-|-|
|messageId|integer|allclear를 조회할 message id|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok: message id에 해당하는 allclear를 조회하는 데 성공한 경우</summary>

  ```
  {
    "data": [
      {
        "allClearResponseId": 1,
        "type": "PROBLEM",
        "content": "cleartest",
        "allClearId": 1,
        "userId": 5,
        "user": {
          "userId": 5,
          "uid": "tester1",
          "name": "1번로그인예제1",
          "serviceNumber": "11111111",
          "affiliatedUnit": null,
          "militaryRank": null,
          "image": null,
          "enlistmentDate": null
        }
      },
      {
        "allClearResponseId": 2,
        "type": "PROBLEM",
        "content": "cleartest",
        "allClearId": 1,
        "userId": 6,
        "user": {
          "userId": 6,
          "uid": "tester2",
          "name": "2번로그인예제2",
          "serviceNumber": "22222222",
          "affiliatedUnit": null,
          "militaryRank": null,
          "image": null,
          "enlistmentDate": null
        }
      }
    ],
    "message": "get whole all clear reponses"
  }
  ```
  </details>

  <details markdown="1">
  <summary>403 Forbidden: allclear 개설자가 아닌데 해당 API에 접근한 경우</summary>

  ```
  {
    "message": "You are not permitted to access this resource"
  }
  ```
  </details>

  <details markdown="1">
  <summary>404 Not Found: path parameter로 받은 message id가 allclear가 아닌 경우</summary>

  ```
  {
    "message": "All clear does not exist."
  }
  ```
  </details>

</details>
<br>





### 작성한 allclear 응답 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
>  code.seholee.com:8082/**allclear/response/{messageId}**
<details markdown="1">
<summary>detail</summary>

user가 path parameter로 받은 메시지 id에 해당하는 allclear에 작성한 내용을 리턴함.

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Path
|name|type|description|required|
|-|-|-|-|
|messageId|integer|allclear를 조회할 message id|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok: user가 작성한 message id에 해당하는 allclear를 조회하는 데 성공한 경우</summary>

  ```
  {
    "data": {
      "allClearResponseId": 1,
      "type": "PROBLEM",
      "content": "cleartest",
      "allClearId": 1,
      "userId": 5
    },
    "message": "get all clear reponse"
  }
  ```
  </details>

  <details markdown="1">
  <summary>404 Not Found: path parameter로 받은 message id가 allclear가 아닌 경우</summary>

  ```
  {
    "message": "All clear does not exist."
  }
  ```
  </details>

</details>
<br>





### allclear 응답 작성
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=brightgreen" height=20> <br>
> code.seholee.com:8082/**allclear/response/create**
<details markdown="1">
<summary>detail</summary>

parameter로 받은 message id의 allclear에 내용을 작성함.

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Body
|name|type|description|required|
|-|-|-|-|
|messageId|integer|[작성할 allclear에 해당하는 message id|**Required**|
|allClearResponseType|enum('PROBLEM', 'CLEAR')|응답 종류|**Required**|
|content|string|응답 내용|**Required**|


#### Response
  <details markdown="1">
  <summary>200 Ok: user가 작성한 message id에 해당하는 allclear를 조회하는 데 성공한 경우</summary>

  ```
  {
    "message": "success"
  }
  ```
  </details>

  <details markdown="1">
  <summary>404 Not Found: parameter로 받은 message id가 allclear가 아닌 경우</summary>

  ```
  {
    "message": "All clear does not exist."
  }
  ```
  </details>

</details>
<br>



# chatroom
### 소속 채팅방 정보 목록 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**chatroom/my**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 로그인 된 경우</summary>

  ```
  {
      "data" : <chatRoomData>,
      "message" : "found all matching chatrooms"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>



### 소속 채팅방 정보 목록 및 읽지 않은 메시지 개수 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**chatroom/myUnreads**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|


#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 로그인 된 경우</summary>

  ```
  {
      "data" : {<ChatroomAndNumOfUnreadMessages>...},
      "message" : "found all matching chatrooms and unread messages number"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>


### 채팅방 정보 조회 by id
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**chatroom/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Path
|name|type|description|required|
|-|-|-|-|
|id|integer|채팅방 아이디|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 로그인 된 경우</summary>

  ```
  {
      "data" : {
          <chatroomWithKey>},
      "message" : "found the matching chatroom"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>

### 채팅방 참여자 조회 by id
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**chatroom/getAllUsersInfo/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Path
|name|type|description|required|
|-|-|-|-|
|id|integer|채팅방 아이디|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 로그인 된 경우</summary>

  ```
  {
      "data" : {
        <User>... },
      "message" : "success"
  }
  ```

  </details>
  이외의 에러코드 작성 바람

</details>
<br>

### 채팅방 사용자 추가
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=brightgreen" height=20> <br>
> code.seholee.com:8082/**chatroom/invite**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Body
|name|type|description|required|
|-|-|-|-|
|chatroomId|int|채팅방 아이디|**Required**|
|targetUserIds|int|초대할 사용자 아이디|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 로그인 된 경우</summary>

  ```
  {
      "message" : "success"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>

### 모든 친구 리스트 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**chatroom/getAllFriends**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 로그인 된 경우</summary>

  ```
  {
      "data" : {
         <User>...},
      "message" : "found all friends for the user"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>

### 채팅방 생성
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=brightgreen" height=20> <br>
> code.seholee.com:8082/**chatroom/create**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Body
|name|type|description|required|
|-|-|-|-|
|name|string|채팅방 이름|**Required**|
|targetUserIds|number[]|초대할 사용자 리스트|**Required**|
|msgExpTime|number|메시지 보관 기간|**Required**|
|commanderUserIds|number[]|상급자 사용자 아이디|**Required**|
|removeAfterRead|boolean|읽은 후 삭제 설정|**Required**|
|removeType |ChatRemoveType|삭제 설정|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 로그인 된 경우</summary>

  ```
  {
      "data" : {
          <chatroomInfo>},
      "message" : "success"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>

### 채팅방 정보 수정
> <img src="https://img.shields.io/static/v1?label=&message=PUT&color=orange" height=20> <br>
> code.seholee.com:8082/**chatroom/modify**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Body
|name|type|description|required|
|-|-|-|-|
|name|string|채팅방 이름|**Required**|
|targetUserIds|number[]|초대할 사용자 리스트|**Required**|
|msgExpTime|number|메시지 보관 기간|**Required**|
|removeAfterRead|boolean|읽은 후 삭제 설정|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 로그인 된 경우</summary>

  ```
  {
      "message" : "success"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>

### 암호화 된 채팅방 키 저장
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**chatroom/chatroomKey**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Body
|name|type|description|required|
|-|-|-|-|
|forChatroomId|string|채팅방 아이디|**Required**|
|forUserId|string|사용자 아이디|**Required**|
|encryptedKey |string|암호화 키|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 요청된 경우</summary>

  ```
  {
      "message" : "success"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>

### 채팅방 키 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**chatroom/getChatroomKey/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Path
|name|type|description|required|
|-|-|-|-|
|id|string|채팅방 아이디|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 요청된 경우</summary>

  ```
  {
      "data" : {
          "encryptedKey": <encryptedKey>,
        },
      "message" : "success"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>






### 최상급자 ID 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=blue" height=20> <br>
> code.seholee.com:8082/**chatroom/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Path
|name|type|description|required|
|-|-|-|-|
|id|string|채팅방 아이디|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 로그인 된 경우</summary>

  ```
  {
      "data" : {
      "userId":<userId>    
},
      "message" : "success"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>





### 채팅방 삭제
> <img src="https://img.shields.io/static/v1?label=&message=DELETE&color=red" height=20> <br>
> code.seholee.com:8082/**chatroom/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters
##### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

##### Path
|name|type|description|required|
|-|-|-|-|
|id|string|채팅방 아이디|**Required**|

#### Response
  <details markdown="1">
  <summary>200 Ok : 성공적으로 로그인 된 경우</summary>

  ```
  {
      "message" : "success"
  }
  ```
  </details>
  이외의 에러코드 작성 바람

</details>
<br>







# socket event
token 문제로 연결되지 않는 경우 connect_error를 전송.
 - invalid token인 경우 Wrong authentication token
 - token이 없는 경우 Authentication token missing

socket event는 [발송자]:[이벤트 명] 형식으로 만듭니다.

## Client-side
### 소켓 초기 연결
<details markdown="1">
<summary>detail</summary>

소켓 초기 연결. auth에 넣는 [사용자 토큰]으로 사용자를 식별함.
#### Connect Option
|namespace|path|transports|reconnectionAttempts|auth|
|-|-|-|-|-|
|/chat|/socket.io|['websocket']|2|{token: [사용자 토큰]}|

  <details markdown="1">
  <summary>example</summary>

  ```
  io(env.prod.apiBaseUrl + '/chat', {
    path: '/socket.io',
    transports: ['websocket'],
    reconnectionAttempts: 2,
    auth: { token: userToken },
  });
  ```
  </details>
</details>

  
<br>




### 속해있는 모든 채팅방 소켓 room들에 접속 요청
> <img src="https://img.shields.io/static/v1?label=&message=EMIT&color=brightgreen"> <br>
> client:joinAllChatrooms
<details markdown="1">
<summary>detail</summary>

해당 사용자가 속해있는 모든 room에 접속 요청을 보냄.
#### Message Object
|name|type|description|required|
|-|-|-|-|
|chatroomIds|integer[]|사용자가 속해있는 room id 리스트|Required|

  <details markdown="1">
  <summary>example</summary>

  ```
  socket.emit("client:joinAllChatrooms", [1, 2]);
  ```
  </details>
</details>
<br>





### 채팅방 소켓 room에 접속 요청
> <img src="https://img.shields.io/static/v1?label=&message=EMIT&color=brightgreen"> <br>
> client:joinChatroom
<details markdown="1">
<summary>detail</summary>

해당 사용자가 접속하고자 하는 room에 접속 요청을 보냄.
#### Message Object
|name|type|description|required|
|-|-|-|-|
|chatroomId|integer|접속하고자 하는 room id|Required|

  <details markdown="1">
  <summary>example</summary>

  ```
  socket.emit("client:joinChatroom", 1);
  ```
  </details>
</details>
<br>





### 채팅 전송 요청
> <img src="https://img.shields.io/static/v1?label=&message=EMIT&color=brightgreen"> <br>
> client:joinChatroom
<details markdown="1">
<summary>detail</summary>

해당 사용자가 접속하고자 하는 room에 접속 요청을 보냄.
#### Message Object
|name|type|description|required|
|-|-|-|-|
|message|IMessageSendDto|보내고자 하는 메시지 Object|Required|

  <details markdown="1">
  <summary>example</summary>

  ```
  const message: IMessageSendDto = {
    text: [메시지 내용],
    belongChatroomId: [채팅방 ID],
    deleteTime: [삭제 시간],
    sendTime: [보내는 시간],
    hasQuickReplies: [AllClear 여부],
  };

  socket.emit('client:speakMessage', message);
  ```
  </details>
</details>
<br>





### 채팅 수신
> <img src="https://img.shields.io/static/v1?label=&message=ON&color=blue"> <br>
> server:hearMessage
<details markdown="1">
<summary>detail</summary>

해당 사용자에게 메시지가 발송되었을 때, 실시간으로 메시지를 띄워 줌.
#### Message Object
|name|type|description|required|
|-|-|-|-|
|messageDto|IMessageDto|수신받은 메시지 Object|Required|

  <details markdown="1">
  <summary>example</summary>

  ```
  socket.on('server:hearMessage', (messageDto: IMessageDto) => {
    console.log("메시지를 수신했습니다.");
    ...
  }
  ```
  </details>
</details>
<br>





### 채팅 알림
> <img src="https://img.shields.io/static/v1?label=&message=ON&color=blue"> <br>
> server:notificateMessage
<details markdown="1">
<summary>detail</summary>

해당 사용자에게 메시지가 발송되었을 때, 메시지가 왔다는 알림을 띄워 줌.
#### Message Object
|name|type|description|required|
|-|-|-|-|
|content|string|수신받은 메시지 내용|Required|

  <details markdown="1">
  <summary>example</summary>

  ```
  socket.on('server:notificateMessage', (content: string) => {
    console.log("메시지 수신, 내용: " + content);
    ...
  });
  ```
  </details>
</details>
<br>





## Server-side
### 채팅방 전체 접속 요청 처리
> <img src="https://img.shields.io/static/v1?label=&message=ON&color=blue"> <br>
> client:joinAllChatrooms
<details markdown="1">
<summary>detail</summary>

사용자가 요청한 속한 채팅방 전체 접속 요청을 처리함.
#### Message Object
|name|type|description|required|
|-|-|-|-|
|chatroomIds|integer[]|사용자가 접속하고자 하는 room id 리스트|Required|

  <details markdown="1">
  <summary>example</summary>

  ```
  socket.on("client:joinAllChatrooms", (chatroomIds: number[]) =>{
    console.log("client의 socket room 전체 접속 요청: " + chatroomIds);
    ...
  });
  ```
  </details>
</details>
<br>





### 채팅방 접속 요청 처리
> <img src="https://img.shields.io/static/v1?label=&message=ON&color=blue"> <br>
> client:joinChatroom
<details markdown="1">
<summary>detail</summary>

사용자가 요청한 채팅방 접속 요청을 처리함.
#### Message Object
|name|type|description|required|
|-|-|-|-|
|chatroomId|integer|사용자가 접속하고자 하는 room id|Required|

  <details markdown="1">
  <summary>example</summary>

  ```
  socket.on("client:joinChatroom", (chatroomId: number) =>{
    console.log("client의 socket room 접속 요청: " + chatroomId);
    ...
  });
  ```
  </details>
</details>
<br>





### 채팅 전송 요청 처리
> <img src="https://img.shields.io/static/v1?label=&message=ON&color=blue"> <br>
> client:speakMessage
<details markdown="1">
<summary>detail</summary>

사용자가 요청한 메시지 전송 요청을 처리함.
#### Message Object
|name|type|description|required|
|-|-|-|-|
|message|IMessageDto|보내고자 하는 메시지 Object|Required|

  <details markdown="1">
  <summary>example</summary>

  ```
  socket.on("client:speakMessage", (iMessageDto: IMessageDto) =>{
    console.log("client가 메시지 전송: " + iMessageDto);
    ...
  });
  ```
  </details>
</details>
<br>





### 해당 채팅방에 메시지 전송
> <img src="https://img.shields.io/static/v1?label=&message=EMIT&color=brightgreen"> <br>
> server:hearMessage
<details markdown="1">
<summary>detail</summary>

사용자가 채팅 전송 요청을 했을 때 해당 room에 메시지를 전송함.
#### Message Object
|name|type|description|required|
|-|-|-|-|
|iMessageDto|IMessageDto|전송할 메시지 Object|Required|

  <details markdown="1">
  <summary>example</summary>

  ```
  // 해당 room에 속해있는 모든 client에게 뿌립니다.
  const iMessageDto: IMessageDto = {
    _id: [메시지 ID],
    text: [메시지 내용],
    senderId: [보낸 사람],
    belongChatroomId: [채팅방 ID],
    deleteTime: [삭제 시간],
    sendTime: [보내는 시간],
    hasQuickReplies: [AllClear 여부],
  };
  io.in([채팅방 ID]).emit("server:hearMessage", iMessageDto);
  ```
  </details>
</details>
<br>





### 채팅 알림 전송
> <img src="https://img.shields.io/static/v1?label=&message=EMIT&color=brightgreen"> <br>
> server:notificateMessage
<details markdown="1">
<summary>detail</summary>

사용자가 채팅 전송 요청을 했을 때 해당 room에 속한 사용자들에게 메시지가 왔다는 알림을 전송함.
#### Message Object
|name|type|description|required|
|-|-|-|-|
|content|string|수신받은 메시지 내용|Required|

  <details markdown="1">
  <summary>example</summary>

  ```
  let content = "메시지 알림";
  io.in([채팅방 ID]).emit("server:notificateMessage", content);
  ```
  </details>
</details>
<br>