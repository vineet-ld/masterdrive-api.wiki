# /user/password/reset/token
Get the reset token

* **URL:** /user/password/reset/token

* **Method:** `GET`

* **URL Params:** None

* **Data Params:**
  
  | Properties  | Values    | Description |
  | ----------- | --------- | ----------- |
  | `email`     | String    | Required |
  | `redirectUrl ` | String    | Required |

* **Authentication:** One Time Authentication 

* **Success Response**

  Status Code: 200 OK

  Headers:

  | Name        | Values    | 
  | ----------- | --------- | 
  | `x-reset`    | String    |  

* **Error Responses**

  * **Invalid or missing temporary token**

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
    url: "/user/password/reset/token",
    dataType: "json",
    type : "GET",
    headers: {
      "x-code": "The 'code' query parameter on the reset url received in the email"
    },
    success : function(r) {
      console.log(r);
    }
  });
```
***


[Update the Password]()