# List of Definitions

**Term**  
Definition

**Authentication**  
The process of securely verifying the identity of a user (Citizen or Admin) accessing the Digital Town Management System.

**Bcrypt**  
A specialized cryptographic hashing algorithm used to securely encrypt citizen passwords prior to saving them in the database.

**Caching (Redis)**  
The practice of storing frequently accessed system data (like daily news or marketplace directories) in high-speed temporary memory to provide near-instant loading times.

**Citizen / Resident**  
The primary end-user who utilizes the platform to report civic issues, browse community events, and locate localized services.

**Cloudinary**  
A third-party cloud service used within the platform to securely store and deliver high-resolution image uploads accompanying grievance tickets.

**Denormalization**  
A database design strategy used in NoSQL (MongoDB) where related data is nested together in a single document to increase read performance instead of strictly separating them.

**Graceful Error Handling**  
Development practice where server failures are caught intentionally so the user interface displays a helpful error message (e.g., "System under load") rather than permanently freezing.

**Grievance**  
A formal community ticket representing an infrastructural or civic complaint (such as a broken streetlight) submitted by a citizen for municipal review.

**Integration Testing**  
A software testing phase checking how different modules (e.g., the React frontend communicating with the Express.js backend) function together securely in unison.

**Leaflet Mapping**  
An open-source interactive mapping integration used within the system to dynamically plot local service coordinates for citizens.

**Marketplace Directory**  
An integrated module acting as a localized catalog allowing citizens to view and discover shops and businesses within their town boundaries.

**Mongoose Schema**  
A structured architecture definition bridging Node.js business logic to the flexible MongoDB database, ensuring incoming data follows strict rules.

**Payload**  
The actual functional data transmitted in an API request, such as the text inside a news broadcast or the location parameters of a grievance.

**Rate Limiting**  
A strict backend security measure that restricts the number of API requests a single user can make in a given timeframe to prevent system servers from being overwhelmed.

**Role-Based Access Control (RBAC)**  
An authorization system that actively restricts application capabilities based on the defined role of the user (e.g., Citizen vs. Town Administrator).

**Services Directory**  
A comprehensive digital catalog within the application where specific civic infrastructure segments (Health, Education, Utilities) are cleanly listed.

**Town Administrator / Municipal Official**  
A privileged user whose operational goal is to monitor administrative dashboards, structurally resolve citizen grievances, and publish official town announcements.

**Unit Testing**  
An individual testing phase targeting strictly specific, isolated segments of code in the backend to ensure basic computation mechanisms function correctly without external dependencies.

**User Acceptance Testing (UAT)**  
The final, real-world phase of software testing where actual municipal staff or townsfolk test the live staging application to confirm it practically resolves their needs.
