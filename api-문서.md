# friends
**친구 생성**
----

* **URL**

  /friends

* **Method:**

  `POST`
  
*  **URL Params**
  None

* **Data Params**

    **Required:**
 
   `followingId:[integer]`


* **Success Response:**

  * **Code:** 201 <br />
    **Content:** `{ data:{followerId: number,followingId: number}, message : "created" }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ message : "Authentication token missing" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message : "Wrong authentication token" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ message : "friendData is empty" }` OR `ValidationError`

  OR

  * **Code:** 409 CONFLICT <br />
    **Content:** `{ message : "This follower id ${friendData.followerId} not exists" }` OR `{ message : "This friend follwer-${friendData.followerId} and followind-${friendData.followerId} already exists" }`

**친구 조회**
----

* **URL**

  /friends

* **Method:**

  `GET`
  
*  **URL Params**
  None

* **Data Params**

   **Required:**
 
   `followingId:[integer]`


* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ data:[{
  userId: number,
  uid: string,
  name: string,
  serviceNumber: string,
  affiliatedUnit: string | null,
  militaryRank: string | null,
  image: string | null,
  enlistmentDate: Date | null
}...], message : "findFriends by userid ${userId}" }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ message : "Authentication token missing" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message : "Wrong authentication token" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ message : "UserId is empty" }` OR `ValidationError`

  OR

  * **Code:** 409 CONFLICT <br />
    **Content:** `{ message : "User doesn't exist" }`

**친구 삭제**
----

* **URL**

  /friends

* **Method:**

  `DELETE`
  
*  **URL Params**
  None

* **Data Params**

    **Required:**
 
   `followingId:[integer]`


* **Success Response:**

  * **Code:** 201 <br />
    **Content:** `{ data:{count:1}, message : "deleted" }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ message : "Authentication token missing" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message : "Wrong authentication token" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ message : "friendData is empty" }` OR `ValidationError`

  OR

  * **Code:** 409 CONFLICT <br />
    **Content:** `{ message : "Friends doesn't exist" }` OR `{ message : "User doesn't existId" }`