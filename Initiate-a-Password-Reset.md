# /user/password/reset/init
Initiates the process of resetting a password

* **URL:** /user/password/reset/init

* **Method:** `POST`

* **URL Params:** None

* **Data Params:**
  
  | Properties  | Values    | Description |
  | ----------- | --------- | ----------- |
  | `email`     | String    | Required |

* **Authentication:** Not Required

* **Success Response**

  Status Code: 202 Accepted

  Content: None

* **Error Responses**

  * **Invalid or missing parameters**

    Status Code: 400 Bad Request

  * **User not found**

    Status Code: 404 Not Found

  **Content**

  | Name        | Values    | 
  | ----------- | --------- | 
  | `type`      | String    |
  | `messages`  | Array     |
  | `status`    | Number    |

* **Sample Call**
```javascript
  $.ajax({
    url: "/user/password/reset/init",
    dataType: "json",
    type : "POST",
    data : {
      email:"vineet@test.com"
    },
    success : function(r) {
      console.log(r);
    }
  });
```

* **Comment**

  This call does not send anything in the response. Instead, email is sent to the requester of change password 
  with a reset link. The reset link will be FE_DOMAIN/password/reset?code=kbkkcnkcbabcweio2o2, where FE_DOMAIN 
  is the environment variable set denoting the front-end domain

  Configure your front-end to listen to /password/reset. The code parameter added to the URL is the temporary 
  code needed to get the reset token.

***


[Get Reset Token](https://github.com/vineet-ld/masterdrive-api/wiki/Get-Reset-Token)