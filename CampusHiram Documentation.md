# CampusHiram Documentation
## 1. Project overview, Objectives, and Scope
### 1.1 Overview
CampusHiram is a web-based rental platform exclusively designed for Rizal Technological University (RTU) students. It provides a convenient way to borrow and lend items within the campus instead of purchasing things they may only need temporarily. Through the website, students can browse item categories, search for available items, view rental prices, and book items for their preferred rental period. They can also offer their own belongings for rent by uploading item details and setting their preferred prices. The system also includes notifications and messaging features to provide booking updates and help students arrange meetups inside the campus.

The system has two main roles: Borrowers and Lenders. Borrowers can search for available items, view item information, submit booking requests, choose pickup and return schedules, communicate with lenders, track their bookings, and submit reviews. Lenders can create and manage item listings, set rental prices, review incoming booking requests, approve or decline bookings, manage active rentals, and inspect returned items. Both roles can be performed using the same student account, allowing students to borrow and lend items whenever needed.

---

### 1.2 Objectives
1. Provide convenient access to rental items by allowing students to search, browse, and book available items without needing to purchase them.
2. Encourage affordable and accessible student-to-student rentals by allowing lenders to set their own reasonable rental prices.
3. Promote trust and organized transactions through student verification, ratings, notifications, and an in-platform messaging feature for coordinating meetups.

---

### 1.3 Scope

***Scope:***

- Student account registration and login
- RTU email verification
- Student profile and verification document submission
- Browsing and searching available rental items
- Viewing item details and lender information
- Creating and managing item listings
- Setting rental prices
- Submitting and managing booking requests
- Selecting pickup and return schedules
- Lender approval and management of bookings
- Tracking active and completed rentals
- Reporting issues with returned items
- Borrower and lender messaging
- Notifications for booking-related activities and reviews
- Submitting ratings and reviews after completed bookings

***Out of scope:***

- Online payment gateway and digital payment processing
- Physical item delivery services
- Push notifications
- Administrator approval of student verification documents
- Dedicated structured item return-condition tracking

---

## 2. System architecture

### 2.1 System Architecture Overview
CampusHiram uses a three-layer web architecture consisting of a Frontend, a Backend/API, and a Database, supported by external libraries and services. When a student interacts with the website (such as logging in, browsing items, or booking an item), the frontend captures the user action and sends an HTTP API request to the backend. The backend validates the request, enforces authentication and business rules, and executes SQL queries against the database. The database then stores or retrieves the requested records, and the backend sends a JSON response back to the frontend to update the user interface. 


```text
STUDENT (Browser)
   |
   v
FRONTEND (HTML5 / CSS / JavaScript)
   |  HTTP API Request (JSON / FormData)
   v
BACKEND / API (Node.js / Express.js)
   |  SQL Query (Parameterized)
   v
DATABASE (MariaDB)
   |  Query Result
   v
BACKEND / API
   |  JSON Response
   v
FRONTEND (Updated Interface)
```

---

### 2.2 Frontend
The frontend is the part of CampusHiram that students interact with when using the website. It uses the following technologies:
1. HTML5 – Provides the structure of the website.
2. CSS – Controls the design and appearance of the pages.
3. JavaScript – Handles user interactions and communicates with the backend API.

The frontend includes the registration and login pages, item listings, item details, booking pages, messaging, and user profiles.

---

### 2.3 Backend / API
The backend is responsible for processing the requests coming from the frontend. CampusHiram uses Node.js and Express.js to handle its backend operations. Its main responsibilities include:
- Processing registration and login requests.
- Checking user authentication.
- Managing item listings.
- Processing booking requests.
- Managing messages and notifications.
- Handling uploaded files.
- Communicating with the database.

---

### 2.4 Database
CampusHiram uses MariaDB to store and manage its information. The database contains records related to student accounts, item listings, bookings, messages, reviews, and notifications. The backend uses SQL queries to save, retrieve, and update the information stored in the database.

---

### 2.5 External Services and Supporting Technologies
The system uses additional packages and services to support its operations.
- Nodemailer – Sends email verification codes using SMTP.
- Multer – Handles uploaded images and documents.
- bcryptjs – Protects user passwords through password hashing.
- JSON Web Token (JWT) – Supports user authentication.
- Helmet – Provides additional HTTP security headers.
- CORS – Controls cross-origin access to the backend API.
- dotenv – Manages environment variables and configuration settings.

---

## 3. Feature walkthrough
Visitors sare users who access the CampusHiram website without logging into an account. The visitor can explore the website and view its available public content. The main visitor features include:
1. Homepage - The homepage introduce CampusHiram and provides access to the main sections of the website.
2. Browse Items - Visitors can explore available rental items displayed on the website.
3. View Item Details - Visitors can check the available information about an item, such as its name, description, and rental price.
4. Student Registration - Visitors can proceed to the registration page to create their own student account.
5. Student Login - Registered students can enter their account credentials to access the system's protected features.

---

### 3.2 Administrator Feature
CampusHiram does not currently have a fully implemented administrator dashboard or administrator approval system.

Student verification is handled through RTU email verification and document submission. However, submitted school IDs and registration forms are not yet reviewed and approved through an administrator interface. The following administrator functions are proposed for future development:
- View registered student accounts.
- Review submitted student verification documents.
- Approve or reject verification requests.
- Monitor item listings and rental activities.
- Manage reported issues and user concerns.

These functions are recommendations and are not currently available as implemented administrator features.

---

### 3.3 Sample Scenario
Scenario: A student wants to borrow a calculator from another RTU student.
1. The student opens the CampusHiram website.
2. The student registers an account using their RTU email address.
3. The student verifies their email and submits the required verification documents.
4. After accessing the account, the student browses the available rental items.
5. The student finds a calculator and opens its item details.
6. The student checks the rental price and available information.
7. The student submits a booking request and selects the preferred pickup and return schedules.
8. The lender receives the booking request and reviews it.
9. The lender approves the booking.
10. Both students communicate through the messaging feature to arrange the meetup.
11. The borrower receives the item and uses it during the agreed rental period.
12. After the rental period, the borrower returns the calculator.
13. The lender checks the returned item and marks the booking as completed if there are no reported issues.
14. The borrower can submit a review after the completed booking.

This scenario demonstrates how CampusHiram connects borrowers and lenders and helps them manage their rental transactions through one platform.

---

## 4. APl and database integration details

### 4.1 How the Frontend Talks to the API
CampusHiram uses an API to connect the frontend and backend. The frontend communicates with the backend using JavaScript Fetch and HTTP requests. The API allows the frontend to send information and receive responses from the server. The communication process works as follows:
1. A student performs an action on the website, such as logging in or requesting an item.
2. The frontend collects the information entered by the student.
3. JavaScript sends an HTTP request to the backend API.
4. Express.js receives and processes the request.
5. The backend checks the submitted information and performs the required operation.
6. If database information is needed, the backend sends SQL queries to MariaDB.
7. The backend returns a response to the frontend.
8. The frontend displays the result to the student.

The system uses different HTTP methods depending on the operation:
- GET – Retrieves information.
- POST – Creates or submits information.
- PATCH – Updates existing information.
- DELETE – Removes information when supported by the endpoint.

---

### 4.2 API Endpoints
CampusHiram uses different API endpoints to manage its features.
| HTTP Method | API Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/register` | Registers a new student account | 
| GET | `/api/items/` | Retrieves available rental |
| GET | `/api/items/:id` | Retrieves the details of a specific item |
| POST | `/api/lender/items` | Creates a new item listing |
| POST | `/api/bookings` | Submits a rental booking request |
| GET | `/api/lender/bookings` | Retrieves the lender's booking requests |
| PATCH | `/api/lender/bookings/:reference/status` | Updates the status of a booking |
| POST | `/api/lender/bookings/:reference/issue` | Reports an issue with a returned item |
| POST | `/api/items/:id/reviews` | Submits a review for an eligible item |

These endpoints allow the frontend to communicate with the backend and perform the system's main operations.

---

### 4.3 Database Design
CampusHiram uses MariaDB as its relational database management system. The database organizes information into different tables to make storing and retrieving records easier. The main database tables include:
- `users` – Stores student account information.
- `email_verification_codes` – Stores email verification records.
- `registration_documents` – Stores references to submitted student verification documents.
- `items` – Stores item listings and rental information.
- `bookings` – Stores rental booking information and status.
- `booking_issues` – Stores reported issues related to bookings.
- `reviews` – Stores student ratings and feedback.
- `conversations` – Stores conversation records between users.
- `messages` – Stores individual messages.
- `notification_reads` – Stores notification read-status information.

The database uses primary keys and foreign keys to connect related records. For example, an item listing is connected to its owner through the owner's user ID. A booking is also connected to the borrower, lender, and rented item. These relationships help maintain organized and consistent records.

---

### 4.4 Database Connection
The backend connects to MariaDB through the `backend/db.js` file. The system uses a database connection pool to manage database connections and allow the backend to execute multiple database operations.

Database connection settings are managed using environment variables, including:
- DB_HOST – Database server address.
- DB_PORT – Database connection port.
- DB_NAME – Database name.
- DB_USER – Database username.
- DB_PASSWORD – Database password.
The backend uses SQL queries to perform database operations such as inserting, retrieving, updating, and deleting records when supported. For important operations such as booking creation, database transactions are used to help ensure that related changes are completed together. If an operation fails, the transaction can be rolled back to prevent incomplete changes.

---

## 5. Technical implementation, development workflow, and deployment details

### 5.1 Project Structure
``` text
CampusHiram/
│
├── assets/
│   └── Images and visual resources
│
├── backend/
│   ├── routes/
│   │   └── API routes for authentication, items, bookings, profiles, and messages
│   │     
│   ├── auth.js          Authentication and authorization
│   ├── db.js             Database connection
│   ├── email.js          Email verification
│   ├── errors.js         Error handling
│   ├── schema.sql        Database structure
│   ├── server.js           Express server
│   ├── uploads.js         File upload handling
│   └── validation.js       Input validation
│
├── pages/
│   └── HTML website pages
│
├── scripts/
│   └── JavaScript functionality and interactions
│
├── styles/
│   └── style.css
│
├── test/
│   ├── api-client.test.js
│   └── validation.test.js
│
├── index.html
├── package.json
├── package-lock.json
└── README.md
```

---

### 5.2 Security Implementation
- Passwords are hashed using bcryptjs instead of being stored as plain text.
- The system uses JSON Web Tokens (JWT) to identify authenticated users when accessing protected API requests.
- The backend uses authentication and authorization middleware to check whether a user is allowed to perform a particular action.
- RTU email verification is required before accessing protected transactions.
- Students must submit both their school ID and registration form before they can access protected borrowing and lending operations.
- User inputs are validated on the backend to prevent invalid information from being processed.
- Uploaded files are checked based on their allowed file types and file signatures before being saved.

---

### 5.3 Development Workflow
The development of CampusHiram involved building the frontend, backend, and database while connecting their functions to create a working rental platform. The group used GitHub for source code management, allowing project files and updates to be organized in a shared repository. The development started with the website pages and their basic functions, including student registration, login, item browsing, and listing management. After establishing the frontend, the backend was developed using Node.js and Express.js to process API requests, validate information, handle authentication, and communicate with the MariaDB database.

---

### 5.4 Setup and Local Deployment (XAMPP)

1. Open the XAMPP Control Panel and start the **MySQL** (MariaDB) module, then open **phpMyAdmin** or the MariaDB shell.
2. Create the `campushiram` database (or run the database creation statements in `backend/schema.sql`) and import/execute `backend/schema.sql` to create all 10 tables and relationships.
3. Copy `.env.example` to `.env` and set your environment variables, including `JWT_SECRET` and your MariaDB connection settings (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`).
4. In the project root, run `npm install`, then start the backend with `npm start` (or `npm run dev` for watch mode) and open the application in your browser.

---

### 5.5 Deployment Status
CampusHiram is currently designed to run in a local development environment using Node.js and MariaDB. It is not yet deployed or hosted online, meaning that the system still requires a properly configured development environment to operate. For future online deployment, the project would need the following improvements:

- Host the Node.js and Express.js backend on an online server.
- Use a hosted MariaDB database instead of relying on a local database installation.
- Configure environment variables for database credentials, JWT settings, and other sensitive information.
- Set up HTTPS to protect information transmitted between users and the server.
- Configure the email service for actual student email verification.
- Store uploaded files in reliable storage with proper access restrictions and backup procedures.
- Test the complete application after deployment to make sure its pages, API requests, and database operations work correctly.

---

## 6. Known Limitations and Proposed Improvements
| Limitation | Proposed Improvement |
| --- | --- |
| Student verification currently relies on RTU email verification and document submission, but there is no administrator approval process to confirm the submitted documents | Add an administrator dashboard where authorized personnel can review submitted school IDs and registration forms and approve or reject student verification requests |
| The return inspection process only supports marking a booking as completed or reporting an issue. It does not have a dedicated structured field for recording the item's condition | Add a return-condition feature where lenders can record the item's condition after every rental and provide details about any damage or missing parts |
| Notifications are generated when requested by the user and are not delivered through real-time push notifications | Add real-time notifications or push notification support so users can receive updates about booking approvals, cancellations, and other important activities |
| The system calculates rental amounts, but it does not have an integrated online payment gateway | Integrate a secure payment gateway in a future version to allow users to pay rental fees through supported digital payment methods |
| The system does not provide a physical delivery service for rented items. Borrowers and lenders must arrange their own pickup and return of items | Consider adding delivery coordination or integration with an external delivery service in a future version |

## 7. Appendix

**A. Source code repository**

The source code repository contains the frontend, backend, database schema, and other files used to develop CampusHiram.
GitHub Repository:
https://github.com/alecknicnic/CampusHiram.git

**B. API documentation**

The API implementation and endpoint definitions are included in the backend folder of the source code repository.
Important API-related files include:

- `backend/server.js`
- `backend/routes/index.js`
- `backend/routes/auth.js`
- `backend/routes/items.js`
- `backend/routes/bookings.js`
- `backend/routes/messages.js`
- `backend/routes/profile.js`

These files contain the backend routes and operations used by the frontend to communicate with the system.

**C. Database schema**

- Schema file: `backend/schema.sql` *(confirm exact path)*
- Defines the database tables, keys, and relationships for student accounts, item listings, bookings, messages, reviews, and related records.

**D. Setup guide**

Setup instructions and environment templates are provided in `README.md` and `.env.example`, with scripts defined in `package.json`:
- `npm install` – Installs project dependencies.
- `npm start` – Starts the backend server.
- `npm run dev` – Starts the backend in watch mode.
- `npm test` – Runs automated tests.

The database must also be configured before the application can properly access stored information.

**E. Other supporting documents**
- Project Proposal: *CampusHiram: An RTU Student-to-Student Item Rental Website System* — [View Proposal PDF](https://github.com/alecknicnic/CampusHiram/blob/main/CampusHiram_%20An%20RTU%20Student-to-Student%20Item%20Rental%20Web%20System.pdf)