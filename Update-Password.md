# /user/password/reset
Update the password

* **URL:** /user/password/reset

* **Method:** `PUT`

* **URL Params:** None

* **Data Params:**

  | Properties  | Values    | Description |
  | ----------- | --------- | ----------- |
  | `password`  | String    | Required |

* **Authentication:** Authentication with Reset Token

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
  | `modifiedOn`| Number    |

* **Error Responses**

  * **Missing password field**

    Status Code: 400 Bad request

  * **Invalid or missing reset token**

    Status Code: 401 Unauthorized

  **Content**

  | Name        | Values    | 
  | ----------- | --------- | 
  | `type`      | String    |
  | `messages`  | Array     |
  | `status`    | Number    |

* **Sample Call**
```javascript
  $.ajax({
    url: "/user/password/reset",
    dataType: "json",
    type : "PUT",
    headers: {
      "x-reset": "The token received with GET /user/password/reset/token"
    },
    data: {
      password: "123456"
    },
    success : function(r) {
      console.log(r);
    }
  });
```