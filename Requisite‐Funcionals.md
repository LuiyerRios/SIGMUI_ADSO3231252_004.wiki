## 4. Functional Requirements (FR)

The following requirements define the core capabilities of the **SIGMUI** system. These functionalities serve as the foundation for the architectural design and data models developed in this project.

### Requirements vs. Design Traceability Matrix

| ID | Functional Requirement | Technical Description | Related Diagram |
| :--- | :--- | :--- | :--- |
| **FR-01** | **User Registration** | Allows citizens to create accounts. Passwords must be hashed using **bcrypt** before persistence. | **Sequence:** User Registration Flow |
| **FR-02** | **JWT Authentication** | Secure session management using signed **JSON Web Tokens** to protect API endpoints. | **Architecture:** Logic Layer (Middleware) |
| **FR-03** | **Zone Management** | Admin capability to create, update, or delete parking zones and set total capacity. | **ERD:** Zone Entity |
| **FR-04** | **Spot Reservation** | Real-time selection of parking zones and time-based spot allocation. | **Sequence:** Stay Payment Flow |
| **FR-05** | **Simulated Payment** | Transactional process integrated with an external payment gateway simulator. | **Deployment:** Payment Gateway Node |
| **FR-06** | **Admin Dashboard** | Exclusive interface for monitoring occupancy metrics and managing system users. | **Components:** Administrative Dashboard |

---

## 5. System Design Alignment

To ensure full compliance with the **ADSO - SENA 2026** standards, each requirement is technically mapped as follows:

* **Security (FR-01, FR-02):** Implemented at the **Application Server Node** using industry-standard JWT to secure ports 3000/5000.
* **Availability (FR-03, FR-04):** Logic resides within the **Business Layer**, calculating real-time availability through the 1:M relationship between Zone and Reservation defined in the **ERD**.
* **Transactionality (FR-05):** Guaranteed by the **Composition** relationship (1:1) between Reservation and Payment, ensuring no payment exists without a valid reservation.