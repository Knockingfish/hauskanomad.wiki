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
  http://localhost:5000/auth/verify/{token}
```
* Email verification is achieved with a third party email service: https://outlook.live.com.

## Add Booking
- Endpoint: POST /api/bookings
- Description: Allows users to add a booking by providing details such as start date, end date, number of guests, and number of rooms.
- Response: Returns a success message along with the booking data if the booking is added successfully. If an error occurs, it returns an error message.

**Request Body:**
- startDate (Date, required): Start date of the booking.
- endDate (Date, required): End date of the booking.
- guests (Number, required): Number of guests.
- rooms (Number, required): Number of rooms.
```
curl -X POST \
  http://localhost:5000/api/bookings \
  -H 'Content-Type: application/json' \
  -d '{
    "destination": "Finland",
    "startDate": "2024-03-10T00:00:00.000Z",
    "endDate": "2024-03-15T00:00:00.000Z",
    "guests": 2,
    "rooms": 1
}'
```