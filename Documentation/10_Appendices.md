# Chapter 10: Appendices

# Chapter 10: Appendices

This section provides supplementary material designed to support the understanding, deployment, and ongoing maintenance of the Digital Town Management System. 

## Appendix A: System API Documentation

This section explains the API endpoints provided by the system’s backend. The APIs are built using Express.js and Node.js and are responsible for handling communication between the React frontend, caching layers, and external services such as Cloudinary and MongoDB Atlas. In simple terms, they act as the bridge that allows different parts of the system to exchange data smoothly and efficiently.

### A.1 Authentication Endpoints (/api/auth)
These endpoints handle standard Email/Password authentication for secure system access, separating routes for regular citizens and system administrators.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| POST | `/api/auth/register` | Registers a new citizen user with standard email and password. |
| POST | `/api/auth/login` | Authenticates a user with email and password and returns a JWT bearer token. |
| GET | `/api/auth/me` | Retrieves the authenticated user's profile information. |

Table 10.1: Authentication Module API Specification

### A.2 Grievance / Feedback API (/api/grievance)
Handles the initialization, status tracking, and history retrieval of infrastructural grievance reports.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| POST | `/api/grievance` | Triggers the creation of a new grievance ticket with photographic evidence. |
| GET | `/api/grievance/status/{id}` | Checks the completion status and progress of a previously submitted grievance job. |
| GET | `/api/grievance/history` | Retrieves a paginated history of past civic grievances filtered by status or location. |
| GET | `/api/grievance/{id}` | Retrieves deep administrative details for a specific logged complaint. |

Table 10.2: Grievance Module API Specification

### A.3 News & Alerts API (/api/news)
Handles the dissemination and broadcasting of critical municipal information.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/api/news/` | Generates a complete feed summarizing recent threats, alerts, and system-wide news. |
| POST | `/api/news/` | Admin endpoint that creates and broadcasts a new town alert to the frontend dashboard. |

Table 10.3: News Module API Specification

### A.4 Services Directory & Marketplace API (/api/services)
Connects the client to the underlying public infrastructure and localized commerce queries.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/api/services/` | Retrieves active municipal services and marketplace points of interest, utilizing Redis caching. |
| GET | `/api/services/{id}` | Submits a query for deep facility details, routing instructions, and contact information. |

Table 10.4: Services Module API Endpoint

### A.5 Admin Functionality (/api/admin)
Endpoints restricted to system administrators for managing users and viewing platform-wide intelligence.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/api/admin/users` | Lists all registered citizens within the system. |
| PUT | `/api/admin/users/{user_id}/role` | Updates a user's role, allowing promotion or demotion of admin privileges. |

Table 10.5: Admin Management APIs

### A.6 System Health & Metrics
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/api/health` | Basic system health check, returning API Express.js version and functional status. |
| GET | `/api/health/db` | Verifies the connectivity to the underlying MongoDB Cluster and Redis node. |

Table 10.6: System Monitoring and Configuration APIs

> **Note Content-Types:** All API requests and responses strictly use `application/json` format (unless uploading multi-part Cloudinary form data) and require a valid Bearer JWT in the Authorization header for protected routes.

---

## Appendix B: User Setup Guide

This section gives the necessary instructions to install, configure, and run the Digital Town Management System for development and testing.

### 1. Prerequisites
Before running the system, make sure that the following requirements are available:
*   **Node.js v18 or higher** installed on the system
*   Valid **MongoDB Atlas URI** string
*   Valid **Cloudinary** credentials located in your developer console

### 2. Installation Steps

**Environment Setup**
Navigate to the root directory and install dependencies for the backend and frontend concurrently:
```bash
cd server
npm install
cd ../client
npm install
```

**Authentication Setup**
Create an `.env` file inside the root `/server` directory corresponding to the project secrets. This file allows the system to securely authenticate with MongoDB databases and Cloudinary APIs.

```env
PORT=5000
MONGO_URI=mongodb+srv://<auth_string>
JWT_SECRET=super_secret_dev_key
CLOUDINARY_API_KEY=your_key
```

**Launch the System**
Start the complete application using the following commands:
```bash
# Terminal 1 - Starts the Express.js Backend
cd server
npm start

# Terminal 2 - Starts the Vite React Client
cd client
npm run dev
```
After launching, the backend services and civic dashboard components will start automatically.

### 3. Caching & Memory Management
To maintain structural accuracy and application speeds, the **Redis** module routinely updates.
*   Configure automated flushing securely using background cron jobs inside Node instances.
*   This process periodically purges stale news feeds ensuring newly generated alerts pull fresh data structures directly from MongoDB.

### 4. Main Application (server/index.js)
The `index.js` (or server startup architecture) initializes the Express.js application, configures middleware, registers architectural routes, and manages system services such as MongoDB connections.

**Key Features:**
*   Express.js application initialization
*   CORS middleware configuration restricting insecure origins
*   Mongoose connection bindings and health checks
*   Route registration for authentication, grievances, reporting, and central admin features
