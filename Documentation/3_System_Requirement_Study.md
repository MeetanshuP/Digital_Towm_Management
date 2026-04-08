# 3 System Requirement Study

When developing a unified platform like the Digital Town Management System, understanding the core system requirements is one of the most critical first steps. This phase is all about taking a close look at how the municipality currently communicates, the legacy and fragmented administrative platforms currently in use, and the kinds of bureaucratic bottlenecks that frustrate citizens. It also examines civic compliance requirements, ensuring that the system aligns with municipal data protection and transparency regulations from the very beginning.

In this chapter, we explore the full scope of what the Digital Town Management System needs to do. We evaluate the current manual methods of town administration, identify massive gaps in civic engagement, and consider potential operational hurdles such as delayed grievance resolutions, scattered public notices, and unverified information. Both functional requirements—what the system must systematically do using the MERN stack—and non-functional requirements—how fast and securely it must perform using Redis and JWT—are carefully outlined to provide a complete engineering picture.

By going through this detailed requirement study, the foundation for a highly accessible and strictly reliable digital public square is set. It clarifies exactly how the system will process community news, track local grievances, and aggregate local services securely, while making sure that sensitive citizen data stays incredibly confidential and intact. Following this structured approach ensures that the final Digital Town Management System doesn’t just look good in design—it truly transforms local governance, empowers the local economy, and exceeds the expectations of the town's residents and administrators alike.

## 3.1 Existing System Overview
• The existing town management operations are primarily based on highly manual, paper-based, or physically constrained methods.
• These administrative procedures are typically isolated, implemented exclusively at physical municipal counters or through localized phone operators.
• Civic reports and community grievances are analyzed and resolved using rigid, ledger-based tracking or disjointed email chains.
• General town announcements classify communication priorities manually, often relying heavily on slow, physical mail distributions or isolated bulletin boards.

• Legacy reporting engines require citizens to physically deliver photographic evidence or documents to the town hall for local disputes or infrastructural damage.
• Sender authentication methods for town announcements are virtually non-existent, leaving citizens vulnerable to misinformation or unofficial rumors.
• Each public grievance is generally assigned an arbitrary priority score based purely on manual front-desk staff assessment.
• High-priority civic problems, like dangerous potholes or utility outages, frequently exceed safe response times natively due to lost paperwork.
• Immediate civic alerts or vital news updates are repeatedly delayed because they must pass through traditional, slow physical gateways.

## 3.2 Limitations of the Existing System
• **Dependency on Physical Presence:** Traditional systems depend entirely on physical office hours and paperwork, severely limiting accessibility for working citizens or the elderly.
• **Not Effective Against Real-Time Crises:** New civic emergencies (like sudden weather hazards) are not easily broadcasted, so critical public safety information passes through community channels far too slowly.
• **Limited Understanding of Context:** These legacy systems offer no interactive feedback loop, leaving administrators completely unable to understand the actual meaning or severity of a citizen's complaint without scheduling a physical visit.
• **High Bureaucratic False Positives:** Sometimes critical public complaints are completely misfiled or accidentally ignored, causing vital community issues to be entirely missed.
• **Reliance on Static Record Keeping:** Legacy ledgers and filing cabinets detect only what a staff member writes down, meaning historical data trends (like repeating infrastructural failures) cannot be mathematically analyzed.
• **No Analysis of User Behavior or Needs:** The manual system does not track what local services citizens are actually searching for, so the local economy cannot adapt or cater to the community's demands dynamically.
• **Slow to Adapt in Real Time:** Physical infrastructural updates take massive amounts of time, so the town administration cannot quickly mobilize repairs or adequately respond to sudden public outcries.
• **Scalability Challenges:** Handling large numbers of incoming phone calls during a power outage or storm can completely lock down the current system; updating public records manually is immensely time-consuming.
• **Weak Defense Against Misinformation:** Advanced community rumors or unofficial event cancellations are incredibly difficult to detect or counter quickly, especially when there is no centralized, verified digital source of truth.
• **Dependence on Fragmented Tools:** Municipal tracking mainly depends on completely disconnected tools (standalone emails, physical letters, basic spreadsheets), so unified reporting and transparency cannot be fully achieved.

## 3.3 User Characteristics
The digital transition must securely cater to distinct user demographics:

1. Citizens / Residents (End-Users)
• Technical Literacy: Low to Medium
• Goals:

  o Submit and track personal infrastructural grievance reports
  o Rapidly locate essential public infrastructure (Health, Education, Government)
  o Stay securely informed regarding town hall meetings and civic emergencies
• Interface Needs:
  o Highly intuitive, mobile-responsive layout built with Tailwind CSS
  o One-click ticket submission forms with simple Cloudinary photo uploads
  o Simple, interactive map views via Leaflet for locating community events

2. Town Administrators / Municipal Officials
• Technical Literacy: Medium to High
• Goals:
  o Monitor, analyze, and resolve incoming community grievance tickets
  o Instantly broadcast emergency news payloads or event announcements

• Interface Needs:
  o Comprehensive, secure analytics and grievance monitoring dashboards
  o Clear ticket resolution status indicators (e.g., Pending, In-Progress, Resolved)
  o Secure session persistence utilizing JWT to prevent unauthorized overrides

3. Developers / System Integrators
• Technical Literacy: Expert
• Goals:
  o Maintain robust API infrastructures routing from the Node.js backend
  o Integrate expansive PostgreSQL data or scale Redis memory clusters
  o Deploy platform scaling structures or initiate native React Native expansion
• Interface Needs:
  o Well-documented RESTful endpoints and server configuration models
  o Modular, component-based overarching React/Vite codebase structure
  o Clearly defined `.env` configuration routing and MongoDB schemas

## 3.4 Functional Requirements
The core functional operations the system must process include:

1. User Authentication & Authorization
•R1.1: The system will allow citizens and administrators to register and securely log into their respective dashboard portals.
•R1.2: Authenticated sessions will be securely maintained using JSON Web Tokens (JWT) to prevent unauthorized privilege escalation.
•R1.3: The system will actively hash all user passwords utilizing Bcrypt prior to transferring them to the MongoDB database.

2. News & Event Management (News Module)
•R2.1: The system will allow authorized town administrators to safely create, read, update, and delete (CRUD) official civic announcements and town hall events.
•R2.2: It will render a dynamic, real-time news feed explicitly visible to all registered citizens immediately upon dashboard login.
•R2.3: The system will automatically fetch cached news payloads via Redis to ensure near-instant load times during high-traffic emergency broadcasts.

3. Essential Services Directory (Services Module)
•R3.1: The system will pull localized public infrastructure data (e.g., Health, Education, Public Utilities) via integrated geographic APIs to populate an interactive Services Directory.
•R3.2: It will equip citizens with dynamic search functionality to seamlessly filter essential services by organizational category or proximity radius.
•R3.3: The system will dynamically integrate mapping tools (Leaflet) to physically plot public infrastructure and actively provide point-to-point navigation for citizens.

4. Civic Issue Reporting (Grievance Module)
•R4.1: The system will provide an interactive ticketing portal wherein citizens can formally submit infrastructural complaints (e.g., potholes, broken streetlights).
•R4.2: It will mandate a seamless connection to Cloudinary APIs, enabling citizens to attach high-resolution photographic evidence securely to their grievance tickets.
•R4.3: The system will allow citizens to independently track the real-time administrative resolution status of their specifically submitted tickets directly from their personal UI dashboard.

## 3.5 Non-Functional Requirements

1. Result (Performance)
• The system is designed to provide near-instantaneous load times under normal community operating conditions through robust Redis memory caching.
• End-to-end processing time for grievance submissions may vary slightly depending on the latency of Cloudinary APIs during high-resolution image uploads.
• The Node.js/Express backend will be purposely capable of handling multiple concurrent citizen requests at the same time in a scalable deployment environment.

2. Security
• Encryption: All passwords (using Bcrypt), JSON Web Tokens (JWT), and sensitive user metadata will be securely encrypted when stored or transmitted.
• Minimal Data Retention: The system enforces privacy and security by strictly limiting database exposure strictly to the REST API boundaries.

3. Reliability
• The system will implement robust query and timeout mechanisms to gracefully handle any temporary failures from external services, such as Cloudinary or Leaflet mapping APIs.
• If the primary MongoDB cluster is temporarily unavailable, the system will instantly throw graceful `try/catch` UI fallbacks rather than crashing, ensuring the citizen is informed that the system is under heavy load.

4. Usability & Aesthetics
• The user interface will be fully responsive and optimized to run flawlessly across modern desktop browsers and mobile smartphones.
• The interface will follow modern UI/UX best practices, offering a beautifully designed, clean layout using Tailwind CSS to dramatically lower the learning curve for elderly or less tech-savvy citizens.

## 3.6 Hardware & Software Requirements

### 3.6.1 Software Requirements
• Node.js (v18 or higher) is required as the core asynchronous runtime environment.
• Express.js is used for highly efficient backend REST API development and request handling.
• React (18+) with Vite is used for frontend development, enhanced visualizations, and blazing-fast builds.
• MongoDB (Community or Atlas) is used as the flexible NoSQL database for storing grievances, news layouts, and user profiles.
• PostgreSQL and Redis are utilized for complex relational data handling and lightning-fast memory caching respectively.
• Tailwind CSS and Framer Motion are used for structured, highly responsive UI styling and fluid animations.

### 3.6.2 Hardware Requirements (Local Server Development)
**Minimum Requirements**
o Dual-core CPU capable of handling concurrent Node.js execution threads.
o 4 GB RAM for basic local development and testing the MERN environment.
o At least 2 GB free SSD disk space for database housing and local structural logging.

**Recommended Requirements**
o Quad-core processor (Intel i5/i7 or AWS EC2 equivalent) for rapid backend builds.
o 8 GB RAM or more to fully exploit and maximize Redis memory caching.
o High GPU power is entirely optional, as the system relies heavily on asynchronous CPU operations.

### 3.6.3 Network Requirements
o A stable broadband or mobile internet connection is strictly required for citizens targeting cloud-hosted environments.
o Low-latency connection is preferred for backend API communication (interacting with Cloudinary media buckets and Leaflet).

## 3.7 Constraints
Constraints are essentially the limits or rules that the system must operate within. Understanding these boundaries is crucial to ensure a realistic and reliable design and deployment.

1. UI Constraints: The interface should look modern and attractive, utilizing a clean, highly accessible design system. It must work smoothly on all devices, from budget mobile phones to large screens. The frontend will be built using React and Tailwind CSS, and inline styling will be strictly avoided to keep things clean and consistent.
2. Communication Constraints: All data will be shared securely using APIs over HTTPS, and JSON will be used as the strict data payload format. The system also needs to follow strict API rate limits when communicating with external services like Cloudinary and Leaflet.
3. Hardware Constraints: The system is fully cloud-software-based and only utilizes internet and server storage. Background tasks, like Redis caching or Bcrypt hashing, should run efficiently on the Node.js CPU without needing any powerful GPUs.
4. Application Constraints: It is vital to maintain extreme reliability over complex animations. High-priority grievances will be flagged and pushed to the top instead of being lost in chronological streams. Search querying will run via MongoDB aggregates to keep the system fast.
5. Security Constraints: User data must be fundamentally protected. Passwords will never be stored in plain text, and login will use secure JSON Web Tokens (JWT). All frontend-to-backend communication will be encrypted, and only necessary metadata will be stored.

### 3.7.1 UI Constraints

• **Design Aesthetics**
The system uses a highly modern UI built with Tailwind CSS and Framer Motion to create a premium, civic-tech look. This design approach emphasizes clear hierarchy through simple, high-contrast components, soft shadowing, and subtle gradient overlays. This choice isn’t just about appearance—it aims to build immense trust with citizens, which is especially important for a municipality-focused application. The interface makes it incredibly easy to distinguish routine news from critical emergency alerts, something that older legacy systems miss. 

• **Responsive Adaptability**
The interface is fully responsive and works flawlessly across a wide range of devices and screen sizes, from small budget mobile screens to large expansive desktop monitors. A fluid grid system with native Tailwind media queries ensures the layout behaves consistently, keeping important elements like grievance tracking, emergency news, and map dashboards highly visible and easy to read on any device.

• **Technology Stack Restrictions**
The frontend is strictly built utilizing React for modular, component-based architecture and efficient state management. Tailwind CSS is exclusively used for styling. Inline styling is entirely avoided to keep the codebase maintainable, highly scalable, and consistent.

### 3.7.2 Communication Interface

• **Communication Protocols:** All communication between the React dashboard and the Node.js backend server is actively handled via RESTful APIs over secure HTTPS, ensuring that sensitive citizen data and authentication tokens are fully encrypted in transit. Only standard HTTP methods, such as GET, POST, PUT, and DELETE, are used.
• **Data Exchange Format:** JSON is the absolute required format for all data transfer. This ensures lightweight communication, rapid parsing on the React client side, and strict compatibility with modern web standards. Formats like XML or binary encoding are disallowed out of the API scope.
• **API Rate Limiting:** The system architecture must securely respect the usage limits of external services. Cloudinary enforces media upload limits, and Leaflet enforces map tile querying limits. The architecture includes `try/catch` request block handling to gracefully manage rate-limiting, preventing UI disruptions during high town-traffic.

### 3.7.3 Hardware Interface

• **Software-Defined Architecture:** The system is fully software-based and does not require complex local municipal hardware like physical server vaults or biometric scanners. Hardware interaction is limited purely to the cloud host machine’s network interfaces and SSD storage for MongoDB databases and Redis memory clusters.
• **CPU Optimization:** The system is designed to run efficiently on standard cloud computers without requiring expensive GPUs. All computational elements—including Bcrypt hashing, Redis dictionary manipulation, and JWT signing—are thoroughly optimized for Node.js single-thread CPU execution. The system strictly prioritizes low latency and stable memory execution so community emergency spikes do not crash the host machine.

### 3.7.4 Criticality of Application

1. **Safety-First Routing Logic**
The system follows a fundamentally “Safety First” philosophy. Its primary goal is to ensure absolutely no citizen grievance is ever lost or accidentally discarded due to server failure.
• **False Negatives:** Completely missing a critical emergency report (like a collapsed road). To combat this, Redis acts as a fail-safe payload buffer.
• **False Positives:** Flagging a duplicate simple complaint (like spotting the same pothole twice). These are grouped geographically rather than aggressively deleted, maintaining strong civic security.

2. **Non-Intrusive Operation**
• Intensive queries, like generating the town event map dynamically, run completely asynchronously so that heavy filtering does not interrupt the citizen's browsing workflow.
• All background API checks operate without delaying the initial inbox or news feed loading.

### 3.7.5 Safety & Security Considerations

• Citizens must access the system over secure, standardized modern browsers to ensure proper TLS handshake safety.
• All communication between the citizen UI and the municipal servers is deeply encrypted using HTTPS/TLS.
• Citizens are independently responsible for keeping their login credentials confidential, while the system mandates strong Bcrypt hashing on the backend.
• Third-party mapping (Leaflet) and media APIs (Cloudinary) integrated into the system are trusted cloud instances that provide an extra layer of system stability.
• Authorized municipal personnel follow strict data policies, preventing insider manipulation of public grievance tickets.

1. **Data Privacy & Authentication**
• Users log in utilizing secure endpoints that instantly generate highly encrypted JSON Web Tokens (JWT), which completely removes the need to store static sessions securely.
• All passwords are automatically salted and hashed utilizing Bcrypt prior to routing to the MongoDB database.

2. **System Integrity & API Security**
• Secure session management is aggressively enforced through JWT Bearer tokens in all API headers, providing a reliable and tamper-proof session mechanism.
• Robust CORS origins restrict the Node.js backend access, permitting only the exact authorized React frontend port to communicate, completely preventing unauthorized external access or hijacking.

3. **Data Handling Robustness**
• The backend routing explicitly utilizes heavily structured Mongoose schemas, ensuring no malformed JSON data can ever breach the secure MongoDB database layers.
• Real-time cache scanning ensures that repetitive citizen queries hit the Redis server, explicitly delivering near-instant loading times across heavy workloads.

4. **Community Accessibility & Moderation**
• The platform enforces fully transparent interfaces, ensuring that administrative event creations provide clear, readable public announcements to the entire community immediately to foster absolute civic trust.

## 3.8 Assumptions & Dependencies

### 1. Assumptions

**1.1 User Assumptions**
• Citizens have a fundamental understanding of how to operate a modern mobile application or web browser.
• Users will securely retain their login credentials and utilize the platform primarily for localized town engagement.
• Town administrators will undergo foundational training to correctly manage the backend moderation dashboard before formal launch.

**1.2 Security Assumptions**
• Authentication is heavily reliant on JWT and Bcrypt properly functioning to lock down user credentials.
• Sensitive Cloudinary and MongoDB API keys are exclusively stored securely injected via `dotenv` environment variables, never hardcoded into the repository.
• The cloud hosting system maintains strong core firewall rules against standard DDoS attacks.

**1.3 Infrastructure Assumptions**
• The external cloud database (MongoDB Atlas) provides structurally stable and highly reliable uptime.
• The hosting server has enough core memory to effectively maintain the Redis caching node.
• Internet connectivity is assumed to be stable for all users engaging with the external map APIs (Leaflet) and media uploads.

**1.4 Development Assumptions**
• React, Node.js, and Express.js runtimes remain explicitly compatible with subsequent minor package patch updates.
• The Mongoose ORM database schemas are completely sufficient for housing the complex relational logic between Users, News, and Grievances.
• The system can easily be horizontally upgraded (scaled) in the future to account for a massive surge in the town's population.

### 2. Dependencies

**2.1 Software Dependencies**
The system relies critically on several core Node.js frameworks and libraries:
• Node.js Backend Runtime Environment (v18 or higher)
• Express.js for routing highly scalable backend REST APIs
• React.js (via Vite) for structurally generating all dynamic frontend component architectures
• Mongoose for bridging the Node.js logic visually to the MongoDB NoSQL database
• Bcrypt & JSON Web Token (JWT) libraries for executing internal security hashing
Any fundamental failure, deprecation, or massive vulnerability in these core NPM libraries could directly affect the system's runtime capability.

**2.2 Infrastructure Dependencies**
• Cloudinary APIs for processing and hosting citizen grievance photos
• MongoDB Atlas or localized clusters for housing the entire data ecosystem securely
• Redis Server for executing all high-speed memory caching requests
• Reliable cloud architecture hosting environment (e.g., Render, AWS, Vercel) to deploy the MERN application

**2.3 Hardware Dependencies**
• Server infrastructure capable of handling massive concurrent asynchronous I/O requests effectively
• Recommended minimum 4GB RAM internally on the server specifically to maintain rapid Redis memory inference
• User devices capable of simply running a modern CSS3/HTML5 web browser gracefully

**2.4 Security Dependencies**
• Exclusive secure cloud management of environment (`.env`) deployment vars
• Proper backend setup of API rate limiting to completely block spamming of the grievance module
• Continuous automated NPM auditing tools checking for any deprecated frontend/backend dependencies
