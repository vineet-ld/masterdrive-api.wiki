# /user/login
Sign in a user

* **URL:** /user/login

* **Method:** `POST`

* **URL Params:** None

* **Data Params:**
  
  | Properties  | Values    | Description |
  | ----------- | --------- | ----------- |
  | `email`     | String    | Required |
  | `password ` | String    | Required |

* **Authentication:** Not Required

* **Success Response**

  Status Code: 200 OK

  Headers:

  | Name        | Values    | 
  | ----------- | --------- | 
  | `x-auth`    | String    |  

  Content:
  
  | Name        | Values    | 
  | ----------- | --------- | 
  | `_id`       | String    |
  | `name`      | String    |
  | `email`     | String    |
  | `createdOn` | Number    |
  | `modifiedOn`| Number or `null`|

* **Error Responses**

  * **Invalid or missing parameters**

    Status Code: 400 Bad Request

  * **Authentication Failed**

    Status Code: 401 Unauthorized

  * **Unverified User**

    Status Code: 403 Forbidden

  **Content**

  | Name        | Values    | 
  | ----------- | --------- | 
  | `type`      | String    |
  | `messages`  | Array     |
  | `status`    | Number    |

* **Sample Call**
```javascript
  $.ajax({
    url: "/user/login",
    dataType: "json",
    type : "POST",
    data : {
      email:"vineet@test.com",
      password:"123456"
    },
    success : function(r) {
      console.log(r);
    }
  });
```