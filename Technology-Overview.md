### Overview:
The MERN stack (MongoDB, Express.js, React.js, Node.js) has been chosen for our travel agency website due to its relative ease of use, relying on previously familiar ReactJS and NodeJS for fullstack development. 

The addition of MongoDB allowed a smooth and relatively easy process of creating a database, as compared to SQL databases which the team was more familiar at the start of development.

### Libraries Used:
- **react:** chosen for the teams familiarity with this frontend framework. An ideal choice in a project for which the frontend was de-emphasized.

- **axios:** used for easy communication between our front- and backend.
  
- **react-datepicker:** compared to the vanilla date input, this provided a consistent interface across all tested browsers.
  
- **react-router-dom:** vital for our multi-page website, an unexpectedly useful when redirection was later introduced for some pages.
  
- **react-scripts:** automated initialization of the frontend for testing. Likely unnecessary in hindsight.

- **cors:** Utilized to handle Cross-Origin Resource Sharing (CORS) policies, allowing the frontend to securely communicate with the backend across different domains.

- **mongoose:** Acts as an Object Data Modeling (ODM) library for MongoDB, simplifying interactions with the database and providing schema-based validation.

- **bcrypt:** Employed for hashing and salting passwords, enhancing security by securely storing user credentials.

- **express:** Used as the web application framework for Node.js, providing a robust set of features for building RESTful APIs and handling server-side logic.

- **UUID:** Implemented for generating universally unique identifiers, ensuring unique keys for database records and enhancing data integrity.

- **nodemailer:** Integrated for sending transactional emails such as booking confirmations or password reset instructions, enhancing communication with users.
