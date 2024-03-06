As the title suggests, here the MongoDB schema for this project are listed and documented.

---

### User Schema
- **Description:** This schema defines the structure for storing user information in the MongoDB database. It includes fields such as email, password, username, emailVerified, and emailVerificationToken.
- **Fields:**
  1. `email` (String, required): User's email address.
  2. `password` (String, required): User's password (hashed for security).
  3. `username` (String, required): User's username.
  4. `emailVerified` (Boolean, default: false): Indicates whether the user's email address has been verified.
  5. `emailVerificationToken` (String): Token used for email verification.
- **Method:**
  - `comparePassword(candidatePassword)`: A method to compare the provided password with the hashed password stored in the database.
- **Usage:**
  - This schema is used for defining the structure of user documents in the MongoDB collection.

### Booking Schema
- **Description:** This schema defines the structure for storing booking information in the MongoDB database. It includes fields such as startDate, endDate, guests, and rooms.
- **Fields:**
  1. `startDate` (Date, required): Start date of the booking.
  2. `endDate` (Date, required): End date of the booking.
  3. `guests` (Number, required): Number of guests for the booking.
  4. `rooms` (Number, required): Number of rooms booked.
- **Usage:**
  - This schema is used for defining the structure of booking documents in the MongoDB collection.
