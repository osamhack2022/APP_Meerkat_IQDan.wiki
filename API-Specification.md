# template
> **GET**  code.seholee.com:8082/**example**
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
## 로그인
> **POST**  code.seholee.com:8082/**auth/login**
<details markdown="1">
<summary>detail</summary>

로그인 기능

### Parameters
#### Body
|name|type|description|required|
|-|-|-|-|
|uid|string|로그인 할 사용자의 아이디|**Required**|
|password|string|로그인 할 사용자의 비밀번호|**Required**|

### Response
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


## 로그아웃
> **GET**  code.seholee.com:8082/**auth/logout**
<details markdown="1">
<summary>detail</summary>

로그아웃 기능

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

# users
## 사용자 생성
> **POST**  code.seholee.com:8082/**users**
<details markdown="1">
<summary>detail</summary>

사용자 생성 api

### Parameters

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





## 친구 조회
> **GET**  code.seholee.com:8082/**friends**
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





## 친구 삭제
> **DELETE**  code.seholee.com:8082/**friends**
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


# friends
## 친구 추가
> **POST**  code.seholee.com:8082/**friends**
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





## 친구 조회
> **GET**  code.seholee.com:8082/**friends**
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





## 친구 삭제
> **DELETE**  code.seholee.com:8082/**friends**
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
## allclear 생성
> **POST**  code.seholee.com:8082/**allclear/create**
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





## allclear 응답 전체 조회
> **GET**  code.seholee.com:8082/**allclear/response/all/{messageId}**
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





## 작성한 allclear 응답 조회
> **GET**  code.seholee.com:8082/**allclear/response/{messageId}**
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





## allclear 응답 작성
> **POST**  code.seholee.com:8082/**allclear/response/create**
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