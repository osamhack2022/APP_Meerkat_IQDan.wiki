
<img src="https://img.shields.io/static/v1?label=&message=GET&color=green">
<img src="https://img.shields.io/static/v1?label=&message=POST&color=orange">
<img src="https://img.shields.io/static/v1?label=&message=PUT&color=blue">
<img src="https://img.shields.io/static/v1?label=&message=DELETE&color=red">

# template
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**example**
<details markdown="1">
<summary>Operational Summary</summary>

Operational description

### Parameters
#### Path
|name|type|description|required|
|-|-|-|-|
|id|type|parameter description(optional)|Optional or Required|

#### Headers
|name|type|description|required|
|-|-|-|-|
|id|type|parameter description(optional)|Optional or Required|

#### Cookies
|name|type|description|required|
|-|-|-|-|
|id|type|parameter description(optional)|Optional or Required|

#### Body
|name|type|description|required|
|-|-|-|-|
|id|type|parameter description(optional)|Optional or Required|

### Response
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
#### 로그인
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=orange" height=20> <br>
> code.seholee.com:8082/**auth/login**
<details markdown="1">
<summary>detail</summary>

#### Parameters
###### Body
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
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**auth/logout**
<details markdown="1">
<summary>detail</summary>

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**message/{id}**
<details markdown="1">
<summary>detail</summary>

### Parameters
#### Path
|name|type|description|required|
|-|-|-|-|
|id|integer|채팅방 아이디|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=orange" height=20> <br>
> code.seholee.com:8082/**message/setRecentRead**
<details markdown="1">
<summary>detail</summary>


### Parameters
#### Body
|name|type|description|required|
|-|-|-|-|
|chatroomId|integer|채팅방 아이디|**Required**|
|recentMessageId|integer|최근 메시지 아이디|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**message/unread**
<details markdown="1">
<summary>detail</summary>


### Parameters
#### Body
|name|type|description|required|
|-|-|-|-|
|chatroomId|integer|채팅방 아이디|**Required**|
|recentMessageId|integer|최근 메시지 아이디|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**read**
<details markdown="1">
<summary>detail</summary>

### Parameters
#### Path
|name|type|description|required|
|-|-|-|-|
|chatroomId|integer|채팅방 아이디|**Required**|
|recentMessageId|integer|최근 메시지 아이디|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=orange" height=20> <br>
> code.seholee.com:8082/**users**
<details markdown="1">
<summary>detail</summary>

사용자 생성 api

### Parameters

#### Body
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

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=orange" height=20> <br>
> code.seholee.com:8082/**users**/**friends**
<details markdown="1">
<summary>detail</summary>

### Parameters

#### Body
|name|type|description|required|
|-|-|-|-|
|name|String|성명|**Required**|
|serviceNumber|String|군번|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**users/{id}**
<details markdown="1">
<summary>detail</summary>

### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Path
|name|type|description|required|
|-|-|-|-|
|id|integer|조회할 사용자의 id|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**users/me**
<details markdown="1">
<summary>detail</summary>

### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=PUT&color=blue" height=20> <br>
> code.seholee.com:8082/**users/updateUserInfo**
<details markdown="1">
<summary>detail</summary>

### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Body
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

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=PUT&color=blue" height=20> <br>
>  code.seholee.com:8082/**users/updateUserPw**
<details markdown="1">
<summary>detail</summary>

### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Body
|name|type|description|required|
|-|-|-|-|
|currentPassword|String|현재 비밀번호|**Required**|
|password|String|수정된 비밀번호|**Required**|


### Response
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


### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Path
|name|type|description|required|
|-|-|-|-|
|id|integer|삭제할 사용자의 id|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=orange" height=20> <br>
>  code.seholee.com:8082/**users**/**publicKey**
<details markdown="1">
<summary>detail</summary>

### Parameters

#### Body
|name|type|description|required|
|-|-|-|-|
|publicKey|String|퍼블릭키|**Required**|


### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
>  code.seholee.com:8082/**publicKey**
<details markdown="1">
<summary>detail</summary>

### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Path
|name|type|description|required|
|-|-|-|-|
|id|integer|조회할 사용자의 id|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=orange" height=20> <br>
> code.seholee.com:8082/**friends**
<details markdown="1">
<summary>detail</summary>

현 사용자의 친구를 추가하는 기능

### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Body
|name|type|description|required|
|-|-|-|-|
|followingId|integer|친구 추가 할 사용자의 userId|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**friends**
<details markdown="1">
<summary>detail</summary>

현 사용자의 친구를 조회하는 기능

### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

### Response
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

### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Body
|name|type|description|required|
|-|-|-|-|
|followingId|integer|친구 추가 할 사용자의 userId|**Required**|

### Response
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

# socketio
token 문제로 연결되지 않는 경우, connect_error에 invalid라면 Wrong authentication token, 없다면 Authentication token missing를 리턴.





# allclear (이상무)
### allclear 생성
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=orange" height=20> <br>
>  code.seholee.com:8082/**allclear/create**
<details markdown="1">
<summary>detail</summary>

parameter로 받은 메시지를 [이상무 보고allclear]로 만들어줌.

### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Body
|name|type|description|required|
|-|-|-|-|
|messageId|integer|allclear로 만들 message id|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
>  code.seholee.com:8082/**allclear/response/all/{messageId}**
<details markdown="1">
<summary>detail</summary>

path parameter로 받은 메시지 id에 해당하는 allclear 응답 전체를 사용자와 함께 리턴함.

### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Path
|name|type|description|required|
|-|-|-|-|
|messageId|integer|allclear를 조회할 message id|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
>  code.seholee.com:8082/**allclear/response/{messageId}**
<details markdown="1">
<summary>detail</summary>

user가 path parameter로 받은 메시지 id에 해당하는 allclear에 작성한 내용을 리턴함.

### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Path
|name|type|description|required|
|-|-|-|-|
|messageId|integer|allclear를 조회할 message id|**Required**|

### Response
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
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=orange" height=20> <br>
> code.seholee.com:8082/**allclear/response/create**
<details markdown="1">
<summary>detail</summary>

parameter로 받은 message id의 allclear에 내용을 작성함.

### Parameters
#### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

#### Body
|name|type|description|required|
|-|-|-|-|
|messageId|integer|[작성할 allclear에 해당하는 message id|**Required**|
|allClearResponseType|enum('PROBLEM', 'CLEAR')|응답 종류|**Required**|
|content|string|응답 내용|**Required**|


### Response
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



# chatRoom
#### 소속 채팅방 정보 목록 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**chatroom/my**
<details markdown="1">
<summary>detail</summary>

#### Parameters
###### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

###### Body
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



#### 소속 채팅방 정보 목록 및 읽지 않은 메시지 개수 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**chatroom/myUnreads**
<details markdown="1">
<summary>detail</summary>

#### Parameters
###### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

###### Body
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


#### 채팅방 정보 조회 by id
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**chatroom/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters
###### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

###### Body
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

#### 채팅방 사용자 조회 by id
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**chatroom/getAllUsersInfo/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters

###### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

###### Body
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

#### 채팅방 사용자 추가
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=orange" height=20> <br>
> code.seholee.com:8082/**chatroom/invite**
<details markdown="1">
<summary>detail</summary>

#### Parameters

###### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

###### Body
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

#### 모든 친구 호출
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**chatroom/getAllFriends**
<details markdown="1">
<summary>detail</summary>

#### Parameters
###### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

###### Body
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

#### 채팅방 생성
> <img src="https://img.shields.io/static/v1?label=&message=POST&color=orange" height=20> <br>
> code.seholee.com:8082/**chatroom/create**
<details markdown="1">
<summary>detail</summary>

#### Parameters
###### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

###### Body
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

#### 채팅방 정보 수정
> <img src="https://img.shields.io/static/v1?label=&message=PUT&color=blue" height=20> <br>
> code.seholee.com:8082/**chatroom/modify**
<details markdown="1">
<summary>detail</summary>

#### Parameters
###### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

###### Body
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

#### 암호화 된 채팅방 키 저장
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**chatroom/chatroomKey**
<details markdown="1">
<summary>detail</summary>

#### Parameters

###### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

###### Body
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

#### 채팅방 키 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**chatroom/getChatroomKey/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters

###### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

###### Body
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

#### 최상급자 ID 조회
> <img src="https://img.shields.io/static/v1?label=&message=GET&color=green" height=20> <br>
> code.seholee.com:8082/**chatroom/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters
###### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

###### Body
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

#### 채팅방 삭제
> <img src="https://img.shields.io/static/v1?label=&message=DELETE&color=red" height=20> <br>
> code.seholee.com:8082/**chatroom/{id}**
<details markdown="1">
<summary>detail</summary>

#### Parameters
###### Headers
|name|type|description|required|
|-|-|-|-|
|Authorization|Bearer [TOKEN] 형식의 string|사용자 인증 정보가 들어있는 토큰|**Required**|

###### Body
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