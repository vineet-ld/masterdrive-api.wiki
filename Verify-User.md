# /user/verify
Verifies the user

* **URL:** /user/verify

* **Method:** `PUT`

* **URL Params:** None

* **Data Params:** None

* **Authentication:** Verification Token Required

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

  * **Invalid or missing verification token**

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
    url: "/user/verify",
    dataType: "json",
    type : "PUT",
    headers : {
      "x-verify": "code parameter in the verification link"
    },
    success : function(r) {
      console.log(r);
    }
  });
```