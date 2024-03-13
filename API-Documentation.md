This page contains documentation for the APIs in use in this project.
* How to make requests to these APIs.
* Expected responses.
* Examples are only provided using cURL as Postman was never used in this project's development.

---

## Register User
- Endpoint: POST /api/register
- Description: Allows users to register by providing their email, password, and username.
- Response: Returns a success message if registration is successful. If the user already exists, it returns an error message.

**Request Body:**
- email (String, required): User's email 
- password (String, required): User's password.
- username (String, required): User's desired username.  
```
curl -X POST \
  http://localhost:5000/api/register \
  -H 'Content-Type: application/json' \
  -d '{
    "email": "example@example.com",
    "password": "password123",
    "username": "exampleuser"
}'
```
* Passwords are salted and hashed prior to being sent to the database.

## Login User
- Endpoint: POST /api/login
- Description: Allows users to log in by providing their email or username and password.
- Response: Returns a success message along with the user object if login is successful. If the user doesn't exist or the password is incorrect, it returns an error message.

**Request Body:**
- email (String, optional): User's email address.
- username (String, optional): User's username.
- password (String, required): User's password.
```
curl -X POST \
  http://localhost:5000/api/login \
  -H 'Content-Type: application/json' \
  -d '{
    "email": "example@example.com",
    "password": "password123"
}'
```

## Subscribe to Newsletter
- Endpoint: POST /api/subscribe
- Description: Allows users to subscribe to the newsletter by providing their email address.
- Response: Returns a success message if subscription is successful. If an error occurs, it returns an error message.

**Request Body:**
- email (String, required): User's email address.
```
curl -X POST \
  http://localhost:5000/api/subscribe \
  -H 'Content-Type: application/json' \
  -d '{
    "email": "example@example.com"
}'
```

## Verify Email
- Endpoint: GET /api/verify/:token
- Description: Allows users to verify their email address using a verification token received via email.
- Response: Redirects the user to a success page if verification is successful. If the token is invalid or expired, it returns an error message.

**Path Parameters:**
- token (String, required): Verification token sent via email.
```
curl -X GET \
  http://localhost:5000/api/verify/{token}
```
* Email verification is achieved with a third party email service: https://outlook.live.com.

## Add Booking
- Endpoint: POST /bookings
- Description: Adds a new booking.
- Request Body:
  - tourId (string, required): ID of the tour booked.
  - userId (string, required): ID of the user making the booking.
  - Any other required fields for the booking.
- Response:
  - Status: 200 OK on success, 500 Internal Server Error on failure.
  - JSON Data:
    - success (boolean): Indicates if the request was successful.
    - message (string): Message indicating success or failure.
    - data (object): Details of the saved booking.

```
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"tourId": "tour123", "userId": "user123", "date": "2024-03-13"}' \
  http://your-api-url/bookings
```
  
## Get Bookings
- Endpoint: GET /bookings
- Description: Fetches all bookings.
- Response:
  - Status: 200 OK on success, 500 Internal Server Error on failure.
  - JSON Data:
    - success (boolean): Indicates if the request was successful.
    - message (string): Message indicating success or failure.
    - data (array): Array of booking objects.

```
curl -X GET http://your-api-url/bookings
```

## Delete Booking
- Endpoint: DELETE /bookings/:id
- Description: Deletes a booking by ID.
- Path Parameters:
  - id (string): ID of the booking to be deleted.
- Response:
  - Status: 200 OK on success, 404 Not Found if the booking doesn't exist, 500 Internal Server Error on failure.
  - JSON Data:
    - success (boolean): Indicates if the request was successful.
    - message (string): Message indicating success or failure.
    - data (object): Details of the deleted booking.

```
curl -X DELETE http://your-api-url/bookings/booking123
```

## Authentication Middleware
- Description: Middleware function to authenticate incoming requests by validating JWT tokens.
- Dependencies:
  - `jsonwebtoken`: Used for token verification.
  - `dotenv`: Used for loading environment variables.
  - `User` model: Represents the user data model.
- Environment Variables:
  - `JWT_SECRET`: Secret key used for JWT token signing and verification.
- Middleware Functionality:
  - Extracts JWT token from the request header.
  - Verifies the token using the JWT secret.
  - Finds the corresponding user in the database based on the decoded token's user ID.
  - Attaches the authenticated user object to the request object (`req.user`).
  - Passes control to the next middleware function if authentication is successful.
  - Responds with an error message if authentication fails.