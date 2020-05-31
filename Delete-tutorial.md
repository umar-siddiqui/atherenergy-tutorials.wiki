**Delete Tutorial**
  
    Deletes a single tutorial.

* **URL**

  `/api/v1/tutorial/:id`

* **Method:**

  `DELETE`

* **Header**

  `Authorization: Bearer [apiKey]`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"createdAt":1590896395729,"updatedAt":1590896395729,"id":1,"title":"Nodejs Tutorial 101","summary":"This is a nodejs tutorial","author":"John Smit","status":"draft","content":"First tutorial"}`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `Not found`

  * **Code:** 400 Bad Request <br />
    **Content:** ```{"code":"E_INVALID_CRITERIA","details":"Could not use the provided `where` clause.  Could not filter by `id`: Does not match the declared data type of the corresponding attribute.  1 error validating value: \n • Specified value (a string: '1a') doesn't match the expected type: 'number'","message":"The server could not fulfill this request (`DELETE /api/v1/tutorial/1a`) due to a problem with the parameters that were sent.  See the `details` for more info."}```

    OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `Unauthorized`

    OR

  * **Code:** 500 Internal Server Error <br />
    **Content:** `Internal Server Error`

* **Sample Call:**

  ```bash
  curl -X DELETE "http://18.157.118.128/api/v1/tutorial/1" \
      -H "accept: text/json" \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer FASDASDASDASD_somerandomkey_34fqfsffwfevvwEWEWQ"
  ```