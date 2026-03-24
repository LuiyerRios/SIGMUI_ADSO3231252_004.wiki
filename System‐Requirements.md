## 4. System Requirements (SRS ADSO - 2026)

This section defines the functional capabilities and technical constraints of the **SIGMUI** platform, ensuring a robust and professional parking management solution.

### 4.1 Functional Requirements (FR)
These requirements define the specific behaviors and services the system provides to its users.

| ID | Requirement | Description | Related Design |
| :--- | :--- | :--- | :--- |
| **FR-01** | **User Registration** | Allows citizens to create accounts with hashed passwords via **bcrypt**. | **Sequence:** Registration Flow |
| **FR-02** | **JWT Authentication** | Secure session management using **JSON Web Tokens** with a 1-hour expiration. | **Architecture:** Logic Layer |
| **FR-03** | **Zone Management** | Admin capability to manage parking zones, locations, and total capacities. | **ERD:** Zone Entity |
| **FR-04** | **Spot Reservation** | Real-time selection and allocation of parking spots based on availability. | **Sequence:** Reservation Flow |
| **FR-05** | **Simulated Payment** | Transactional process integrated with an external payment gateway simulator. | **Deployment:** Payment Node |
| **FR-06** | **Admin Dashboard** | Centralized interface for monitoring occupancy metrics and user management. | **Components:** Admin Panel |

---

### 4.2 Non-Functional Requirements (NFR)
These technical metrics define the quality, security, and performance standards of the project.

#### 🔐 Security & Access Control
* **Data Protection:** All passwords must be encrypted using the **bcrypt** algorithm.
* **Session Integrity:** Implementation of **JWT** with a strict **1-hour expiration** policy.
* **Authorization:** Strict **Role-Based Access Control (RBAC)** (Admin, Operator, Client).

#### 🚀 Performance & Scalability
* **Response Time:** The system must maintain a response time of **less than 3 seconds**.
* **Concurrency:** Performance metrics must hold steady under a load of **50 concurrent users**.
* **Architecture:** Modular design to ensure high **maintainability** and independent scaling.

#### 🌐 Availability & Usability
* **Uptime:** Guaranteed **95% availability** within the local development environment.
* **Error Management:** Use of **structured HTTP status codes** (e.g., 200, 400, 401, 500) for all responses.
* **Interface:** **100% Responsive Design** with clear **visual state indicators** (loading, success, error).