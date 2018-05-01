# /account
Adds a new account

* **URL:** /accout

* **Method:** `POST`

* **URL Params:** None

* **Data Params:**
  
  | Properties  | Values    | Description |
  | ----------- | --------- | ----------- |
  | `name`      | String    | Optional, Min Length = 1, Max Length = 50 |
  | `type`      | String    | Required, [GOOGLE_DRIVE or DROPBOX or ONE_DRIVE] |

* **Authentication:** Required

* **Success Response**

  Status Code: 200 OK

  Content:
  
  | Name        | Values    | 
  | ----------- | --------- | 
  | `_id`       | String    |
  | `name`      | String    |
  | `type`      | String    |
  | `createdOn` | Number    |
  | `modifiedOn`| Number or `null`|

* **Error Responses**

  * **Invalid or missing parameters**

    Status Code: 400 Bad Request

  * **Invalid or missing authentication token**

    Status Code: 401 Unauthorized

  * **Duplicate Account Name**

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
    url: "/account",
    dataType: "json",
    type : "POST",
    data : {
      name: "My Cloud Account",
      type: "GOOGLE_DRIVE"
    },
    headers : {
      "x-auth": Authentication Token
    },
    success : function(r) {
      console.log(r);
    }
  });
```
