This page contains documentation for the APIs in use in this project.
* How to make requests to these APIs.
* * For both Postman and cURL.
* Expectable responses from an API request.
* Where to find the start and endpoints in the project.

---

## Register User
- Endpoint: POST /auth/register
- Description: Allows users to register by providing their email, password, and username.
- Response: Returns a success message if registration is successful. If the user already exists, it returns an error message.

**Request Body:**
- email (String, required): User's email 
- password (String, required): User's password.
- username (String, required): User's desired username.  

**Example cURL command**
```
curl -X POST \
  http://localhost:5000/auth/register \
  -H 'Content-Type: application/json' \
  -d '{
    "email": "example@example.com",
    "password": "password123",
    "username": "exampleuser"
}'
```