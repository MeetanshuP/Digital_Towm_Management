# Digital Town Management System

## 1. Project Overview
Digital Town Management System is a web-based platform designed to digitize and streamline town-level civic services and community interactions. Built using the MERN stack (MongoDB, Express.js, React.js, Node.js), the system provides a centralized portal where citizens can view news and events, participate in a community marketplace, and submit feedback or grievances. The platform incorporates secure authentication and role-based access control for users and administrators, ensuring controlled and transparent operations. By integrating structured data management and scalable backend architecture, the system aims to improve efficiency, accountability, and citizen engagement in local governance.

## 2. Modules
The system is divided into several independent modules, each handling a specific piece of functionality:

- **Authentication Module**: Manages user registration, login, and robust role-based access control (Admin, User, Service Provider). Protects private routes and ensures secure operations.
- **Grievance Management**: Allows users to submit complaints or feedback regarding civic issues (e.g., infrastructure, sanitation). Admins can view and resolve these issues to improve accountability.
- **News & Events**: A centralized broadcasting system for local administration. It allows admins to post important municipal news, alerts, and community events, keeping the citizens informed.
- **Service Directory (Services)**: A listing of verified local service providers (like electricians, plumbers, or municipal services). Users can request services and providers can manage their incoming requests.
- **Marketplace**: A digital local community market where citizens can buy, sell, or trade items directly with others in the town.
- **Location & Places**: Integrates maps and location tagging for services, events, and grievances to easily pinpoint where attention or services are required.

## 3. Project Structure
The project follows a standard MERN stack monorepo architecture with distinct `server` and `client` folders.

```text
Digital_town_management/
├── client/                     - Frontend application (React + Vite)
│   ├── public/                 - Static public assets (images, icons)
│   ├── src/                    - React source code
│   │   ├── assets/             - Images, CSS, etc.
│   │   ├── components/         - Reusable UI components (Navbars, Cards, Maps)
│   │   ├── context/            - React Context files for global state management
│   │   ├── hooks/              - Custom React hooks
│   │   ├── pages/              - Main page components (Home, Login, Services, etc.)
│   │   ├── services/           - API client utilities and network calls
│   │   ├── utils/              - Helper utility functions
│   │   ├── App.jsx             - Root React component
│   │   ├── index.css           - Global Tailwind/CSS styles
│   │   └── main.jsx            - React application mount file
│   ├── package.json            - Frontend dependencies and scripts
│   └── vite.config.js          - Vite bundler configuration
│
├── server/                     - Backend application (Node.js + Express)
│   ├── config/                 - Database and environment configuration files
│   ├── controllers/            - Contains the business logic for each route
│   ├── middleware/             - Custom Express middleware (Authentication, Error handling)
│   ├── models/                 - Mongoose database schemas (User, Grievance, Service, etc.)
│   ├── routes/                 - Express API route definitions
│   ├── services/               - Reusable backend core business services
│   ├── tests/                  - Backend unit and integration tests
│   ├── utils/                  - Miscellaneous utility functions
│   ├── index.js                - Main backend entry point
│   └── package.json            - Backend dependencies and scripts
│
├── Documentation/              - Additional project documentation and guides
├── README.md                   - The main documentation file (you are reading this)
└── Digital Town Management...  - Original project abstract and specifications
```

## 4. Setup and Installation Guide

Follow these steps to run the Digital Town Management project locally.

### Prerequisites
Before you start, make sure you have the following installed on your machine:
- **Node.js** (v16.14.0 or higher recommended)
- **MongoDB** (Ensure MongoDB is running locally, or have a MongoDB Atlas connection string)
- **PostgreSQL** (with `psql` shell installed)
- **Git**
- **Docker** (optional, for running Redis)

### Step 1: Clone the repository
Open your terminal or command prompt and clone the repository:
```bash
git clone <your-repository-url>
cd Digital_town_management
```

### Step 2: Redis Server Setup
The backend requires Redis for caching and rate limiting. You can run Redis natively or using Docker.

**Option A: Using Docker (Recommended for all OS)**
1. Ensure Docker Desktop or Docker Engine is running.
2. Open a terminal and run the following command to start a Redis container:
```bash
docker run -d --name redis-server -p 6379:6379 redis
```

**Option B: Natively on Linux (Ubuntu/Debian)**
1. Open a terminal and update packages:
```bash
sudo apt update
```
2. Install Redis:
```bash
sudo apt install redis-server
```
3. Start the Redis service:
```bash
sudo systemctl start redis-server
sudo systemctl enable redis-server
```

### Step 3: PostgreSQL Database Setup
The application requires PostgreSQL for certain database features.

1. **Install PostgreSQL and `psql`**
   - **Windows/Mac**: Download the installer from the [PostgreSQL website](https://www.postgresql.org/download/). Ensure you install the `psql` command-line tools.
   - **Linux (Ubuntu/Debian)**:
     ```bash
     sudo apt update
     sudo apt install postgresql postgresql-contrib
     ```

2. **Create Database and Import Dump File**
   Open your terminal in the directory where `geo_db_backup.dump` is located and run:

   ```bash
   # Create a new database (you will be prompted for the postgres user password)
   psql -U postgres -c "CREATE DATABASE geo_db;"
   
    pg_restore -U postgres -d geo_db -1 geo_db_backup.dump
   ```

### Step 4: Backend Setup
Open a terminal window inside the main folder and navigate to the backend directory:
```bash
cd server
```
Install backend dependencies:
```bash
npm install
```
Create a `.env` file in the `server` folder and add the following required environment variables:
```env
PORT=8000
MONGO_URI=mongodb://127.0.0.1:27017/digital_town_management
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d
CLOUDINARY_CLOUD_NAME=de2wqlir6
CLOUDINARY_API_KEY=574191596365877
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
DB_PASSWORD=your_db_password(postgres)
NEWS_API_KEY=81d0f07a763b4a8eb7deb5553a38ad88
```
Start the backend server:
```bash
npm start
# or for development with auto-restart:
npm run dev
```

### Step 5: Frontend Setup
Open a second terminal window inside the main folder and navigate to the frontend directory:
```bash
cd client
```
Install frontend dependencies:
```bash
npm install
```
Create a `.env` file in the `client` folder and add the following:
```env
VITE_API_BASE_URL=http://localhost:8000
```
Start the frontend application:
```bash
npm run dev
```

### Step 6: Access the Application
Once both the backend and frontend are running, you can access the application!
Open your web browser and go to the URL provided by Vite, typically:
[http://localhost:5173/](http://localhost:5173/) (Default Vite port)

Congratulations! You have successfully set up the Digital Town Management System. 
