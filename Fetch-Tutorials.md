**Fetch Tutorials**
  
    Should be able to fetch all or filtered tutorials.

* **URL**

  `/api/v1/tutorial`

* **Method:**

  `GET`

* **Header**

  `Authorization: Bearer [apiKey]`
  
* **URL Params**
  
  **Optional**

  `title=[string]`<br />
  `status=[string]('draft', 'published', 'retracted')`<br />
  `limit=[integer]`<br />
  `skip=[integer]`<br />
  `page=[integer]`<br />
  `pageLimit=[integer](default:50)`<br />


* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[{"createdAt":1590896395729,"updatedAt":1590896395729,"id":1,"title":"Nodejs Tutorial 101","summary":"This is a nodejs tutorial","author":"John Smit","status":"draft","content":"First tutorial"}]`
 
* **Error Response:**
  * **Code:** 400 BAD REQUEST <br />
    **Content:** ```{"cause":{"name":"UsageError","code":"E_INVALID_ARGINS","problems":["Invalid \"status\":\n  · Value ('created') was not in the configured whitelist (draft, published, retracted)"]},"isOperational":true,"code":"E_INVALID_ARGINS","problems":["Invalid \"status\":\n  · Value ('created') was not in the configured whitelist (draft, published, retracted)"]}```

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `Unauthorized`

    OR

  * **Code:** 500 Internal Server Error <br />
    **Content:** `Internal Server Error`

* **Sample Call:**

  ```bash
  # Fetch all published tutorials
  curl -X GET "http://18.157.118.128/api/v1/tutorial?status=published" \
      -H "accept: text/json" \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer FASDASDASDASD_somerandomkey_34fqfsffwfevvwEWEWQ"

  # Fetch all tutorials who title contains Nodejs
  curl -X GET "http://18.157.118.128/api/v1/tutorial?title=Nodejs" \
    -H "accept: text/json" \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer FASDASDASDASD_somerandomkey_34fqfsffwfevvwEWEWQ"

  ```