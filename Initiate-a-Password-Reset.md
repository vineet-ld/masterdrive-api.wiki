# /user/password/reset/init
Initiates the process of resetting a password

* **URL:** /user/password/reset/init

* **Method:** `POST`

* **URL Params:** None

* **Data Params:**
  
  | Properties  | Values    | Description |
  | ----------- | --------- | ----------- |
  | `email`     | String    | Required |
  | `redirectUrl ` | String    | Required |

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
      email:"vineet@test.com",
      redirectUrl:"http://www.masterdrive.us"
    },
    success : function(r) {
      console.log(r);
    }
  });
```

* **Comment**

  This call does not send anything in the response. Instead, email with the `redirectUrl` and the one time 
  temporary token is sent to the recipient requesting the password reset. From the above code sample, the reset 
  password link in the email will look like http://www.masterdrive.us/?code=wejfnjfwfwelfm2j3irj2239jpsidlekwdjp


***


[Get Reset Token](https://github.com/vineet-ld/masterdrive-api/wiki/Get-Reset-Token)