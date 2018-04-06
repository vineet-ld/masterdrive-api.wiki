# /user/logout/all
Logs out the user from all devices

* **URL:** /user/logout/all

* **Method:** `DELETE`

* **URL Params:** None

* **Data Params:** None

* **Authentication:** Required

* **Success Response**

  Status Code: 204 No Content

* **Error Responses**

  * **Invalid or missing authentication token**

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
    url: "/user/logout/all",
    dataType: "json",
    type : "DELETE",
    headers: {
      "x-auth": "auth token received during sign up or sign in"
    },
    success : function(r) {
      console.log(r);
    }
  });
```