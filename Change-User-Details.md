# /user
Change user details

* **URL:** /user

* **Method:** `PUT`

* **URL Params:** None

* **Data Params:**
  
  | Properties  | Values    | Description |
  | ----------- | --------- | ----------- |
  | `name`      | String    | Optional, Min Length = 1, Max Length = 25 |
  | `password ` | String    | Optional |

* **Authentication:** Required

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

  OR

  Success Code: 304 Not Modified

  Content: None

* **Error Responses**

  * **Invalid name parameter**

    Status Code: 400 Bad Request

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
    type : "PUT",
    data : {
      name:"Vineet Dandekar",
      password:"123456"
    },
    success : function(r) {
      console.log(r);
    }
  });
```

* **Comments**

  If the request is made with the password paramater, the password will be changed and a new auth token will be 
  generated, deleting all the previously existing auth tokens.