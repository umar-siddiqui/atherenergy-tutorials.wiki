**Create tutorial**
  
    Should be able to create a tutorial.

* **URL**

  `/api/v1/tutorial`

* **Method:**

  `POST`

* **Header**

  `Authorization: Bearer [apiKey]`
  
*  **URL Params**
  
    `None`

* **Data Params**

   **Required:**

   `title=[string]`<br />
   `author=[string]`<br />
   `status=[string]('draft', 'published', 'retracted')`<br />

   **Optional:**

   `content=[string]`<br />
   `summary=[string]`<br />
  

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"createdAt":1590896395729,"updatedAt":1590896395729,"id":1,"title":"Nodejs Tutorial 101","summary":"This is a nodejs tutorial","author":"John Smit","status":"draft","content":"First tutorial"}`
 
* **Error Response:**

  * **Code:** 400 Bad Request <br />
    **Content:** ```{ "code": "E_INVALID_NEW_RECORD", "details": "Missing value for required attribute `title`.  Expected a string, but instead, got: undefined", "message": "The server could not fulfill this request (`POST /tutorial`) due to a problem with the parameters that were sent.  See the `details` for more info."}```

    OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `Unauthorized`

    OR

  * **Code:** 500 Internal Server Error <br />
    **Content:** `Internal Server Error`

* **Sample Call:**

  ```bash
  curl -X POST "http://18.157.118.128/api/v1/tutorial" \
      -H "accept: text/json" \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer FASDASDASDASD_somerandomkey_34fqfsffwfevvwEWEWQ" \
      -d '
  {
    "title": "Nodejs Tutorial 101",
    "summary": "This is a nodejs tutorial",
    "author": "John Smit",
    "status": "draft",
    "content": "First tutorial"
  }
  '

  ```
