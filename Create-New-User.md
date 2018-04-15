# /user
Creates a new user

* **URL:** /user

* **Method:** `POST`

* **URL Params:** None

* **Data Params:**
  
  | Properties  | Values    | Description |
  | ----------- | --------- | ----------- |
  | `name`      | String    | Required, Min Length = 1, Max Length = 25 |
  | `email`     | String    | Required |
  | `password ` | String    | Required |

* **Authentication:** Not Required

* **Success Response**

  Status Code: 201 Created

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

  * **Duplicate Email ID**

    Status Code: 409 Conflict

  **Content**

  | Name        | Values    | 
  | ----------- | --------- | 
  | `type`      | String    |
  | `messages`  | Array     |
  | `status`    | Number    |

* **Sample Call**
```javascript
  $.ajax({
    url: "/user",
    dataType: "json",
    type : "POST",
    data : {
      name:"Vineet Dandekar",
      email:"vineet@test.com",
      password:"123456"
    },
    success : function(r) {
      console.log(r);
    }
  });
```

* **Comment**

  A new user will be created with the verified property set to `false`. In addition to the `x-auth` token, a `x- 
  verify` token is generated and a verification link is sent to the user's email address.