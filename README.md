# ☕ DELICUTE – Restaurant & Café Management Platform

<p align="center">
  <strong>A Modern Digital Platform for Restaurant Ordering and Management</strong>
</p>

<p align="center">
  A full-stack restaurant platform designed to simplify customer ordering, restaurant operations, and digital food services through web and mobile applications.
</p>

---

## 📌 Table of Contents

1. Project Overview
2. Project Objectives
3. Key Features
4. Application Modules
5. Technology Stack
6. System Architecture
7. Project Workflow
8. Database Management
9. Backend Architecture
10. API Integration
11. Installation and Setup
12. Environment Configuration
13. Running the Application
14. Security Implementation
15. Error Handling
16. Testing
17. Known Issues and Improvements
18. Future Enhancements
19. Project Structure
20. Learning Outcomes
21. Author

---

## 1. Project Overview

**Delicute** is a digital restaurant and café management platform developed to improve the traditional food ordering experience.

The platform consists of a web-based dine-in experience and a mobile-based dine-out ordering application, supported by a centralized backend and database.

The system is designed to provide customers with a convenient way to explore food menus, manage their orders, and interact with restaurant services.

The backend handles application requests, business logic, authentication, and database operations.

### Main Components

- **Dine-In Website:** A web-based platform for customers visiting the café.
- **Dine-Out Mobile Application:** A Flutter-based application for customers placing dine-out orders.
- **Backend Server:** A centralized REST API built using Node.js and Express.js.
- **Database:** MySQL database for storing application information.

## 2. Project Objectives

The primary objectives of Delicute are:

- Digitize restaurant ordering operations.
- Provide an organized digital menu.
- Simplify customer ordering and order management.
- Reduce manual work in restaurant operations.
- Maintain centralized customer and order information.
- Provide a scalable backend architecture.
- Support future integration of additional restaurant services.

## 3. Key Features

### Customer Features

- Browse available food items.
- View food descriptions and pricing.
- Explore restaurant menu categories.
- Manage food selections.
- Place food orders.
- View order information.
- Access customer-related information.

### Dine-In Features

- Digital restaurant website.
- Food menu browsing.
- Customer-friendly ordering interface.
- Integration with backend services.

### Dine-Out Features

- Dedicated Flutter mobile application.
- Mobile-based food ordering workflow.
- Backend connectivity.
- Order data management.

### Backend Features

- REST API architecture.
- Node.js and Express.js server.
- MySQL database connectivity.
- Centralized request handling.
- Backend business logic.
- Environment-based configuration.

*Note: Individual features should be marked as completed only after verifying their implementation in the source code.*

## 4. Application Modules

| Module | Description |
|---|---|
| Customer Module | Customer-related operations |
| Menu Module | Food items and menu management |
| Cart Module | Selected food items |
| Order Module | Order creation and management |
| Dine-In Module | Website-based restaurant experience |
| Dine-Out Module | Mobile-based ordering |
| Backend Module | API and business logic |
| Database Module | Persistent data management |

## 5. Technology Stack

### Frontend – Web Application

- HTML5
- CSS3
- JavaScript
- Web technologies used in the existing frontend

### Mobile Application

- Flutter
- Dart

### Backend

- Node.js
- Express.js
- REST APIs
- mysql2

### Database

- MySQL
- Relational database management
- SQL queries

### Development Tools

- Visual Studio Code
- Postman
- Git
- GitHub
- MySQL Workbench
- npm

## 6. System Architecture

Delicute follows a client-server architecture.

```text
                 DELICUTE PLATFORM
                         |
          +--------------+--------------+
          |                             |
    DINE-IN WEBSITE              DINE-OUT APP
          |                             |
          |                         Flutter
          |                             |
          +--------------+--------------+
                         |
                    HTTP / REST
                         |
                 NODE.JS SERVER
                         |
                   EXPRESS.JS
                         |
              APPLICATION ROUTES
                         |
                 BUSINESS LOGIC
                         |
                  MYSQL DATABASE
                         |
                    delicute_db
```

### Architecture Explanation

**Frontend Layer**

Responsible for displaying the user interface and collecting customer input.

**Backend Layer**

Processes requests, validates data, executes business logic, and communicates with the database.

**Database Layer**

Stores customer, menu, cart, and order-related information.

## 7. Project Workflow

### Customer Ordering Workflow

1. Customer opens the Delicute website or mobile application.
2. Customer explores available food items.
3. Customer selects the required items.
4. Selected items are added to the cart.
5. Customer proceeds with the ordering process.
6. Order information is submitted to the backend.
7. Backend validates and processes the request.
8. Database stores the relevant order information.
9. The application displays the appropriate order response.

### Backend Processing Workflow

```text
Client Request
      |
      v
Express Middleware
      |
      v
Request Validation
      |
      v
Route Controller
      |
      v
Business Logic
      |
      v
MySQL Query
      |
      v
Database Response
      |
      v
JSON Response
      |
      v
Client Application
```

## 8. Database Management

**Database Name:** `delicute_db`

**Database Engine:** MySQL

The database is responsible for maintaining structured application data.

### Main Database Entities

| Entity | Purpose |
|---|---|
| Users | Customer information |
| Menu | Food menu information |
| Menu Items | Individual food items |
| Cart | Customer cart information |
| Cart Items | Items added to carts |
| Orders | Customer order records |
| Order Items | Items associated with orders |
| Addresses | Customer delivery/address details |

The exact table names and relationships should match the SQL schema in the repository.

### Database Responsibilities

- Store customer information.
- Maintain food menu records.
- Manage cart information.
- Store order details.
- Maintain relationships between customers and orders.
- Support data retrieval and modification.

## 9. Backend Architecture

The backend is developed using Node.js and Express.js.

**Backend Configuration**

| Configuration | Value |
|---|---|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MySQL |
| Database Driver | mysql2 |
| Database Name | delicute_db |
| Development Port | 3000 |
| Entry Point | server.js |

### Backend Responsibilities

- Handle incoming HTTP requests.
- Process application API requests.
- Connect to the MySQL database.
- Execute database operations.
- Validate incoming information.
- Return JSON responses.
- Handle application errors.

## 10. API Integration

The backend exposes API endpoints consumed by the web and mobile applications.

The following are API categories, not verified endpoint paths.

| API Category | Responsibility |
|---|---|
| Authentication | Login and customer authentication |
| Users | Customer information |
| Menu | Retrieve menu information |
| Cart | Manage selected items |
| Orders | Create and retrieve orders |
| Addresses | Manage customer addresses |

### API Response Format

Example successful response:

```json
{
  "success": true,
  "message": "Request processed successfully",
  "data": {}
}
```

Example error response:

```json
{
  "success": false,
  "message": "Unable to process request"
}
```

Actual response structures depend on the implemented backend controllers.

## 11. Installation and Setup

### Prerequisites

Install the following software:

- Node.js
- npm
- MySQL Community Server
- Flutter SDK
- Dart SDK
- Visual Studio Code
- Git

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd Delicute
```

### Step 2: Backend Setup

Navigate to the backend folder:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

### Step 3: Database Setup

Open MySQL Workbench or MySQL Command Line.

Create the database:

```sql
CREATE DATABASE delicute_db;
```

Import the project's SQL schema or execute its database initialization scripts.

### Step 4: Environment Configuration

Create a `.env` file inside the backend directory.

Example configuration:

```env
PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=delicute_db

JWT_SECRET=your_secure_secret
CLIENT_URL=http://localhost:5173

NODE_ENV=development
```

Replace the example values with the actual configuration used by your backend.

### Step 5: Start the Backend

```bash
npm start
```

If the project uses a development script:

```bash
npm run dev
```

The backend is expected to run at:

```text
http://localhost:3000
```

### Step 6: Web Application Setup

Navigate to the actual frontend directory:

```bash
cd frontend
```

Install dependencies if the frontend uses npm:

```bash
npm install
```

Start the frontend using the script defined in its `package.json`.

For example:

```bash
npm run dev
```

### Step 7: Mobile Application Setup

Navigate to the Flutter application directory:

```bash
cd delicute_dineout
```

Install Flutter dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

Configure the API base URL to point to the backend server accessible from the mobile device.

## 12. Environment Configuration

Sensitive application configurations are maintained through environment variables.

| Variable | Description |
|---|---|
| PORT | Backend server port |
| DB_HOST | MySQL host |
| DB_USER | MySQL username |
| DB_PASSWORD | MySQL password |
| DB_NAME | Database name |
| JWT_SECRET | Authentication signing secret |
| CLIENT_URL | Frontend origin |
| NODE_ENV | Application environment |

**Important:** Never upload `.env`, database passwords, API keys, or authentication secrets to GitHub.

Add the following to `.gitignore`:

```gitignore
node_modules/
.env
.env.*
!.env.example
build/
dist/
.dart_tool/
.flutter-plugins
```

## 13. Running the Application

The recommended local development sequence is:

1. Start the MySQL service.
2. Verify the `delicute_db` database.
3. Start the Node.js backend.
4. Start the dine-in website.
5. Start the Flutter mobile application.
6. Test the frontend-to-backend communication.
7. Verify database operations.

## 14. Security Implementation

Security considerations for the platform include:

- Environment-based secret management.
- Server-side request validation.
- Secure password storage using an appropriate password hashing algorithm.
- Authentication and authorization.
- Parameterized SQL queries.
- CORS configuration.
- Protection against unauthorized database access.
- Proper error handling without exposing sensitive information.

Only claim security controls as implemented when they are present in the actual source code.

## 15. Error Handling

The application should handle errors related to:

- Database connection failures.
- Invalid customer input.
- Missing menu information.
- Failed order creation.
- Invalid authentication.
- Network communication failures.
- Unexpected backend exceptions.

The backend should return consistent error responses and log technical details securely.

## 16. Testing

Testing should cover the following areas:

| Testing Area | Test Scenario |
|---|---|
| Backend | Server startup and connectivity |
| Database | Database connection and queries |
| Menu | Retrieve menu items |
| Cart | Add, update, and remove items |
| Orders | Create and retrieve orders |
| Integration | Frontend-backend communication |
| Mobile | Flutter application functionality |
| Error Handling | Invalid requests and failures |

Suggested testing tools:

- Postman
- MySQL Workbench
- Flutter testing tools
- Manual integration testing

## 17. Known Issues and Improvements

One previously identified issue in the project was duplicate order creation.

This should be addressed through:

- Duplicate submission prevention.
- Proper request validation.
- Database transaction handling.
- Appropriate order state management.
- Idempotency protection where applicable.

Order creation should be designed so that a repeated request does not accidentally create multiple orders.

Other improvements should be documented as they are identified during testing.

## 18. Future Enhancements

Potential enhancements for Delicute include:

- Online payment gateway integration.
- Real-time order status tracking.
- Push notifications.
- Advanced restaurant administration dashboard.
- Sales and order analytics.
- Customer feedback and ratings.
- Loyalty and reward management.
- Promotional offers and discounts.
- Improved inventory management.
- Production deployment and monitoring.

These are proposed enhancements, not claims of existing functionality.

## 19. Project Structure

The following is an illustrative structure. Actual directory and file names should be adjusted to match the repository.

```text
DELICUTE/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── assets/
│   └── package.json
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   ├── models/
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
├── delicute_dineout/
│   ├── lib/
│   ├── assets/
│   ├── android/
│   ├── ios/
│   └── pubspec.yaml
│
├── database/
│   └── schema.sql
│
├── .gitignore
└── README.md
```

## 20. Learning Outcomes

Working on Delicute involves practical experience with:

- Full-stack application development.
- REST API development.
- Node.js and Express.js.
- Relational database management using MySQL.
- Flutter mobile application development.
- Frontend and backend integration.
- Database-driven application workflows.
- Debugging and resolving application issues.
- Software architecture and project organization.
- Version control using Git and GitHub.

## 21. Author

**Project:** Delicute – Restaurant & Café Management Platform

**Developer:** Sunkireddy Vasudeva Reddy

**Technologies:** Node.js, Express.js, MySQL, Flutter

---

## License

This project is developed for learning and application development purposes. Add an appropriate license before permitting public reuse or distribution.

---

<p align="center">
  <strong>DELICUTE</strong><br/>
  Bringing Restaurant Services into the Digital World.
</p>
