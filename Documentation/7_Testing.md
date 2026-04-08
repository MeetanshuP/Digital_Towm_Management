# 7 Testing

During the testing phase, we validated the Digital Town Management System using the Jest and Supertest frameworks by running both unit tests and integration tests. All the defined test cases ran successfully, which confirmed that the main functionalities and overall system flow were working as expected.

The overall code coverage was around 83.50%. This percentage shows how much of the source code was actually tested during automated testing, and it does not indicate any failure. The coverage was slightly lower because our test cases mainly focused on the core and critical features of the system. Some parts, such as complex edge-case error rendering, third-party map integrations, fallback visual states, and optional administrative analytics, were not fully tested during this phase via automation.

## 7.1 Testing Plan

The testing plan for the system was mainly focused on making sure everything works properly and securely. We started with unit testing to check if the Node.js/Express backend endpoints were working as expected. After that, integration testing was done to see if the system could connect smoothly with the MongoDB database and external services like Cloudinary for image uploads without any issues.

We also checked how well the React front-end components render and handle state management. Along with this, we carried out end-to-end (E2E) testing between the React client and the Express backend. This was important to make sure that real-time civic interactions, like submitting a grievance or posting a marketplace item, work properly, even when handling form data or API latency.

**Testing Plan Objectives:**
The main objectives of testing the System are:
* **Verify Application Logic Accuracy:** Make sure the system correctly handles citizen data, marketplace listings, and grievance submissions, while reducing data misplacement or authentication errors as much as possible.
* **Validate System Integration:** Check how well different parts of the system work together, including the React UI, Node.js backend, MongoDB database, and external APIs (like Cloudinary), to ensure smooth communication.
* **Ensure System Reliability:** Test how the system performs when handling multiple user requests at the same time (e.g., retrieving news feeds), so that it remains stable and works properly under typical community load conditions.
* **Confirm Security Measures:** Verify that JWT authentication and role-based authorization (Citizen vs. Admin) processes are working correctly to keep the local community's data secure.

### 7.1.1 Scope of Testing

The scope of testing defines which system components were tested and which were excluded from the testing process.

| Feature / Component | In-Scope (Tested) | Out-of-Scope (Not Tested) |
| --- | --- | --- |
| **Authentication System** | JWT authentication logic, user login/registration flow, password hashing via bcrypt. | Multi-Factor Authentication (MFA) and mobile OTP verification. |
| **Grievance Module** | Creating complaints, uploading photo evidence, and admin status updates. | Integration with actual municipal physical response systems. |
| **Marketplace Module** | Listing items, basic search and filtering, and viewing product details. | Processing real financial transactions or payment gateway integrations. |
| **Third-Party Integrations** | API communication with Cloudinary for image storage and retrieval. | Load or stress testing of Cloudinary server infrastructure. |
| **Web Client** | Communication between the React frontend and Express backend, including dynamic rendering. | Compatibility testing with legacy browsers such as Internet Explorer 11. |
| **System Load & Concurrency** | Basic concurrent civic requests (viewing news feeds simultaneously). | Large-scale Distributed Denial of Service (DDoS) attack simulations. |

*Table 7.1: System Testing Scope Definition*

## 7.2 Types of Testing

**Testing Environment:**

| Component | Specification / Tool Used |
| --- | --- |
| **Operating System** | Windows 11 / macOS |
| **Hardware Requirements** | Intel Core i5 / 8 GB RAM |
| **Backend Framework** | Node.js environment with Express.js |
| **Frontend Framework** | React.js using Vite build tool |
| **Testing Tools (Backend)** | Jest, Supertest for unit testing and API routing |
| **Testing Tools (Frontend)** | Chrome Developer Tools, React Testing Library, Postman for API testing |

*Table 7.2: System Testing Tools and Environment*

### 7.2.1 Unit testing

Unit testing is mainly done to check the smallest parts of the system individually. It helps make sure that each function, database model, and API endpoint works properly on its own, without depending on other parts of the system.

| Test ID | Module | Test Case | Expected Result | Status |
| --- | --- | --- | --- | --- |
| **UT-01** | Auth Module | Register with a new, valid citizen email and password. | User account is created in MongoDB and HTTP 201 response is returned. | Pass |
| **UT-02** | Auth Module | Attempt registration with an already existing email. | System rejects the request and returns HTTP 400 with “Email already exists”. | Pass |
| **UT-03** | Auth Module | Login with valid credentials. | JWT token is generated and returned with HTTP 200 response. | Pass |
| **UT-04** | Market Engine | Check formatting of a marketplace item price. | Function returns a correctly sanitized numeric value. | Pass |
| **UT-05** | Hash Engine | Pass plain text password into Bcrypt hashing util. | Function returns a uniquely salted hash string. | Pass |
| **UT-06** | Grievance | Pass empty text to the grievance submission controller. | Validation catches the error and returns a 400 "Description required". | Pass |
| **UT-07** | Database | Save a new news post using the Mongoose model. | Data is successfully committed to the database and a valid `_id` is generated. | Pass |

*Table 7.3: Unit Testing*

### 7.2.2 Integration Testing

Integration testing is done to check whether different parts of the system work properly when combined together. It helps make sure that internal modules and external services, like Cloudinary APIs or the MongoDB cluster, can communicate smoothly without any issues.

| Test ID | Module | Test Case | Expected Result | Status |
| --- | --- | --- | --- | --- |
| **IT-01** | Media Upload | Upload a photo payload for a grievance via backend. | Backend correctly forwards the file to Cloudinary and receives a secure URL. | Pass |
| **IT-02** | Db / Services | Retrieve a list of active community services. | API queries MongoDB successfully and returns the list parsing Mongoose schemas correctly. | Pass |
| **IT-03** | Auth / Profiles | Access the secure User Profile endpoint. | Express middleware correctly verifies the JWT and queries the exact user from MongoDB. | Pass |
| **IT-04** | Dashboard | Load Admin Dashboard statistics. | Aggregation pipelines in MongoDB compile totals and return payload cleanly. | Pass |
| **IT-05** | Marketplace | Add a new product and immediately fetch marketplace listing. | Item is saved to DB and the subsequent fetch list correctly includes the new item. | Pass |

*Table 7.4: Integration Testing*

**Focus Areas of Integration Testing**
1. **External API Integration:** We checked whether the Node.js backend connects properly with external services like Cloudinary. We also made sure that the image URLs returned from these APIs are handled correctly and stored in the database.
2. **Database Connectivity:** We tested how Mongoose works with the MongoDB cluster to ensure that citizen data, events, and complaints are stored, updated, and retrieved without any problems.
3. **Middleware Routing:** We verified that the Express.js routing ecosystem properly intercepts requests to run necessary middleware (like file parsers or authentication checks) before hitting main controllers.
4. **JWT Authentication Flow:** We tested the local authentication strategy to confirm that the login process is secure and that JSON Web Tokens are passed seamlessly between React and Express headers.

### 7.2.3 System Testing

System testing is done to check the complete application as a whole. It involves simulating real user actions from the React frontend and seeing how the system responds across the backend services and database.

| Test ID | Module | Test Case | Expected Result | Status |
| --- | --- | --- | --- | --- |
| **ST-01** | End-to-End Flow | Citizen writes a grievance, adds a photo, and clicks Submit. | App captures data, uploads image, saves to DB, and shows a "Success" notification card. | Pass |
| **ST-02** | Dashboard | User navigates to the My Profile tab after creating listings. | All previous products and personal grievances are correctly loaded from the database. | Pass |
| **ST-03** | Authorization | Citizen attempts to access the `/admin/dashboard` URL manually. | React router catches unauthorized role and redirects to the Home page or shows HTTP 403. | Pass |
| **ST-04** | Security | Try to submit a marketplace listing without a valid JWT token. | Request is denied by backend and HTTP 401 Unauthorized response triggers a logout on UI. | Pass |
| **ST-05** | Filtering | User searches for "Plumber" in the Services category. | React client requests filtered data and renders only matching service cards instantly. | Pass |

*Table 7.5: System Test Case Execution Results*

### 7.2.4 User Acceptance Testing (UAT)

User Acceptance Testing (UAT) was carried out to verify that the system meets local administrative requirements and offers a seamless, intuitive experience for citizens. Testing was performed entirely from an end-user perspective to ensure practical usability in real-world civic scenarios.

**Activities Conducted During UAT:**
* Logging in and validating the authentication process.
* Initiating civic complaints (grievances) directly from the user dashboard.
* Reviewing the local news feed, marketplace listings, and service directories.
* Checking system alerts, navigation routing, and form validation messages for clarity.

The system performed reliably across all tested scenarios. Key user-facing features worked as intended, the React interface was straightforward and intuitive, and no critical issues were observed. All major workflows executed successfully, data was saved accurately, and UI notifications were displayed promptly. These observations confirm that the system is fully functional, user-friendly, and ready for deployment to the community.

## 7.3 Testing Techniques

The testing phase for the Digital Town Management System employed a combination of industry-standard methodologies to ensure reliability, security, and functional correctness. Testing was performed from both internal (code-level) and external (user-level) perspectives to thoroughly validate the system. The key testing approaches used are described below.

### 7.3.1 White-Box Testing (Structural Testing)

White-box testing was integrated directly into the backend development process, as the developers had full visibility into the internal source code structure.

**Execution:** Using the Jest framework, scripts were written to exercise different execution paths within the Node.js/Express backend controllers. This included validating exception handling blocks, verifying internal password salting functions, and checking the MongoDB query logic.
**Objective:** The goal was to achieve high code coverage (approximately 83.5%), ensure that internal utilities—such as JWT generation and error formatting—behave correctly, and confirm that system exceptions are properly caught and logged without crashing the Express server.

### 7.3.2 Black-Box Testing (Functional Testing)

Black-box testing focused on verifying the system’s behavior based solely on inputs and outputs, without considering the internal code structure.

**Execution:** Functional testing was performed through Postman for REST APIs and via the React frontend interface. A variety of inputs—including invalid passwords, malformed emails, and missing grievance descriptions—were sent to endpoints to observe system responses.
**Objective:** The aim was to ensure consistent and correct behavior for users interacting with the system. For instance, when an image uploaded was too large, the system reliably returned a "File too large" warning, regardless of the internal parsing logic.

### 7.3.3 Automated Regression Testing

Regression testing ensured that new updates or changes did not break previously working functionality.

**Execution:** An automated suite of test scripts was executed after major frontend or backend updates.
**Objective:** This process provided rapid feedback on system stability. For example, it verified that changes to the Citizen database schema or API routing did not negatively affect existing features like the local marketplace loading functionality.

### 7.3.4 Real-Time UI Testing

Because the system relies on React state changes and immediate feedback, testing client component responsiveness was critical.

**Execution:** Multiple operations (like quickly switching between Marketplace, News, and Service directories) were initiated rapidly to simulate eager user activity.
**Objective:** The goal was to ensure that the React Virtual DOM re-rendered appropriately, that memory leaks were minimized, and that asynchronous API calls did not result in overlapping "loading states" or degraded browser performance.

### 7.3.5 Role-Based Security Testing

Since the system supports distinct roles (Citizen, Admin), specialized evaluation was performed to validate access control boundaries.

**Execution:** Sessions were tested under conflicting role scopes. Scripts tested endpoints requesting admin-only data (like aggregating total town grievances) while logged in as a standard citizen.
**Objective:** To verify the robustness of backend middleware in preventing privilege escalation, ensuring the platform securely isolates community administrative tools from general public access.
