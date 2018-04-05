# /user/me
Gets the logged in user

* **URL:** /user/me

* **Method:** `GET`

* **URL Params:** None

* **Data Params:** None

* **Authentication:** Required

* **Success Response**

  Status Code: 200 OK 

  Content:
  
  | Name        | Values    | 
  | ----------- | --------- | 
  | `_id`       | String    |
  | `name`      | String    |
  | `email`     | String    |
  | `createdOn` | Number    |
  | `modifiedOn`| Number or `null`|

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
    url: "/user",
    dataType: "json",
    type : "GET",
    headers: {
      "x-auth": "auth token received during sign up or sign in"
    },
    success : function(r) {
      console.log(r);
    }
  });
```