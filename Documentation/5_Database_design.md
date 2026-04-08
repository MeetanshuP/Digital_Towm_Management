# Chapter 5: Database Design

The database design forms the backbone of the Digital Town Management System. Built using MongoDB, a NoSQL document database, the design prioritizes scalability, flexibility, and efficient querying capabilities required for a modern local governance and community platform.

## 5.3.1 Table Design & Relationship (Collections & Relationships)

Since the system uses MongoDB, the design relies on "Collections" rather than "Tables", and relationships are established through references (ObjectIDs) or embedding.

### Core Collections and Relationships:

1.  **Users Collection:** The central entity. 
    *   **Relationships:** One-to-many relationships with `Grievance`, `Marketplace`, `News` (author), `Review`, and `ServiceRequest` (as a client).
2.  **Services Collection:** Represents specific services offered in the town.
    *   **Relationships:** Belongs to a `ServiceCategory`. Has a one-to-many relationship with `ServiceRequest`.
3.  **Service Categories Collection:** Categorizes different services.
    *   **Relationships:** One-to-many relationship with `Service`.
4.  **Service Requests Collection:** Tracks bookings or requests for services.
    *   **Relationships:** Connects `User` (requester) and `Service` (requested service).
5.  **Grievances Collection:** Stores complaints and feedback.
    *   **Relationships:** Belongs to a `User`.
6.  **Marketplaces Collection:** Directory of market places within the town.
    *   **Relationships:** Belongs to a `MarketplaceCategory`.
7.  **Reviews Collection:** Handles ratings and feedback.
    *   **Relationships:** Belongs to a `User`. References dynamically to either a `Service` or a `Marketplace` via a polymorphic relationship (`targetModel` and `targetId`).
8.  **Events & News Collections:** Stores town updates.
    *   **Relationships:** `News` belongs to the `User` who posted it.

---

## 5.3.2 Normalization

In the context of MongoDB (NoSQL), normalization and denormalization are balanced depending on data access patterns.

1.  **First Normal Form (1NF) Compliance:**
    *   Each field in our collections contains atomic values. For example, arrays like `roles` in the `User` collection or `images` in `Marketplace` hold distinct string values, avoiding comma-separated lists within a single string.
    *   Unique ObjectIds act as Primary Keys (`_id`) for every document in all collections.

2.  **Second Normal Form (2NF) Compliance:**
    *   All documents contain single-field primary keys (`_id`), so partial dependency on a composite key is naturally eliminated.

3.  **Third Normal Form (3NF) & Denormalization Strategy:**
    *   **Normalization:** Entities like `ServiceCategory` and `User` are separated from `Service`. A service simply stores the `ObjectIds` of its category to avoid repeating category names or user details. This aligns with 3NF.
    *   **Denormalization for Performance:** We use embedded sub-documents where data is rarely updated independently. For instance, `address` is embedded inside the `User` collection and `location` (coordinates) is embedded in the `Service` collection. This reduces the need for expensive `$lookup` operations for frequently accessed grouped data.

---

## 5.3.3 Data Dictionary

Below is the dictionary for the primary collections defining the schema, data types, and constraints.

### 1. User (`users`)
| Field | Data Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `_id` | ObjectId | Primary Key | Unique identifier for the user. |
| `firstName` | String | Required | User's first name. |
| `lastName` | String | Optional | User's last name. |
| `email` | String | Required, Unique | User's email address. |
| `password` | String | Required | Encrypted password. |
| `phone` | String | Optional | Contact number. |
| `role` | String | Enum | Default "user" (options: "user", "admin"). |
| `isRoleSwitchEnabled` | Boolean | Default false | Toggle for role capabilities. |

### 2. Service (`services`)
| Field | Data Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `_id` | ObjectId | Primary Key | Unique identifier for the service. |
| `serviceName` | String | Required | Name of the service. |
| `category` | ObjectId | Foreign Key | Refers to `ServiceCategory` collection. |
| `location` | Object | Optional | GeoJSON Point with `coordinates` array for mapping. |
| `status` | String | Enum | "ACTIVE" or "INACTIVE". |

### 3. Service Request (`servicerequests`)
| Field | Data Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `_id` | ObjectId | Primary Key | Unique request identifier. |
| `user` | ObjectId | Foreign Key | The User making the request. |
| `service` | ObjectId | Foreign Key | The Service being requested. |
| `status` | String | Enum | "PENDING", "ACCEPTED", "COMPLETED", "REJECTED", "CANCELLED". |
| `preferredDate`| Date | Optional | Date requested by client. |

### 4. Grievance (`grievances`)
| Field | Data Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `_id` | ObjectId | Primary Key | Unique grievance identifier. |
| `user` | ObjectId | Foreign Key | The User filing the grievance. |
| `subject` | String | Required | Title/Subject of complaint. |
| `category` | String | Enum | "general", "complaint", "feedback", "suggestion". |
| `priority` | String | Enum | Default "low" (options: "medium", "high", "urgent"). |
| `status` | String | Enum | Default "open" (options: "in_progress", "resolved"). |

### 6. Marketplace (`marketplaces`)
| Field | Data Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `_id` | ObjectId | Primary Key | Unique identifier. |
| `placeName` | String | Required | Name of the marketplace location or shop. |
| `description` | String | Optional | Detailed text description. |
| `category` | ObjectId | Foreign Key | Refers to `MarketplaceCategory`. |
| `state` | String | Optional | State location. |
| `district` | String | Optional | District location. |
| `city` | String | Optional | City location. |
| `address` | String | Optional | Street address. |
| `contactNumber` | String | Optional | Place contact number. |
| `location` | Object | Optional | GeoJSON Point with `coordinates` array for mapping. |
| `images` | Array[String] | Optional | Array of image URLs. |

### 7. Event (`events`)
| Field | Data Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `_id` | ObjectId | Primary Key | Unique identifier. |
| `title` | String | Required | Title of the event. |
| `description` | String | Optional | Detailed event description. |
| `eventDate` | Date | Required | Scheduled date. |
| `eventTime` | String | Optional | Scheduled time. |
| `status` | String | Enum | Default "upcoming" (options: "completed", "upcoming", "cancelled"). |

### 8. News (`news`)
| Field | Data Type | Constraint | Description |
| :--- | :--- | :--- | :--- |
| `_id` | ObjectId | Primary Key | Unique identifier. |
| `title` | String | Required | Headline of the news post. |
| `description` | String | Required | Article content body. |
| `image` | String | Required | Cover image URL. |
| `postedBy` | ObjectId | Foreign Key | Refers to `User` (usually an Admin). |
