# /account/:id
Get an access token and save in database

* **URL:** /account/:id

* **Method:** `PATCH`

* **URL Params:**

  | Properties  | Values    | Description |
  | ----------- | --------- | ----------- |
  | `id`        | String    | Required    |

* **Data Params:**
  
  | Properties  | Values    | Description |
  | ----------- | --------- | ----------- |
  | `code`      | String    | Required    |

* **Authentication:** Required

* **Success Response**

  Status Code: 200 OK 

  Content:
  
  | Name        | Values    | 
  | ----------- | --------- | 
  | `account`   | Object    |
  | `authUrl`   | String    |

  `account` Object:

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

  * **Account not found**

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
    url: "/account/djbwcbduudqgdduq",
    dataType: "json",
    type : "PATCH",
    data : {
      code:"23rn283fhj2d8j01djwdsj80sudj1w8du1u8u180ud1"
    },
    success : function(r) {
      console.log(r);
    }
  });
```
