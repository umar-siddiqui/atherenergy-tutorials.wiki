**Delete All Tutorials**
  
    Deletes all tutorials.

* **URL**

  `/api/v1/tutorial/destroy-all`

* **Method:**

  `POST`

* **Header**

  `Authorization: Bearer [apiKey]`
  
* **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"message": "Soft-deleted all tutorials"}`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `Unauthorized`

    OR

  * **Code:** 500 Internal Server Error <br />
    **Content:** `Internal Server Error`

* **Sample Call:**

  ```bash
  curl -X POST "http://18.157.118.128/api/v1/tutorial/destroy-all" \
      -H "accept: text/json" \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer FASDASDASDASD_somerandomkey_34fqfsffwfevvwEWEWQ"
  ```