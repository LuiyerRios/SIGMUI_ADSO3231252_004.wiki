The following diagrams represent the structural and behavioral blueprints of the **SIGMUI** system.

### Deployment Diagram
* **Description:** Shows the physical infrastructure, including the **Node.js Application Server**, the **PostgreSQL Database Node**, and the client-side environments.
* **Purpose:** Maps the hardware and software distribution, including secure communication through specific ports.

## Deployment-diagram
![Deployment](images/Deployment-diagram.png)

***

### Sequence Diagram (Registration & Reservation)
* **Description:** Depicts the step-by-step interaction between the User, the Controller, and the Database for critical workflows.
* **Purpose:** Validates the flow of the **JWT Authentication** and the business logic for real-time spot allocation.
## Sequence-Diagram1

<img width="751" height="401" alt="Sequence Diagram drawio" src="https://github.com/user-attachments/assets/cbb44a08-d7bc-4c83-b945-6b4e06042544" />


***

### Use Case Diagram
* **Description:** Illustrates the interactions between the **System Actors** (Admin, Operator, Citizen) and the platform's core functionalities.
* **Purpose:** Defines the system's boundary and ensures all **Functional Requirements** are addressed for each user role.
## Sequence-Diagram2

![Sequence2](images/Sequence-Diagram2.png)
***

### Entity-Relationship Diagram (ERD/MER)
* **Description:** Represents the logical data structure, including core entities like **User, Vehicle, Zone, Reservation,** and **Payment**.
* **Purpose:** Defines the relationships and constraints (PK/FK) required to maintain data integrity and support complex queries.

## MER
<img width="1371" height="901" alt="MER-Página-1 drawio" src="https://github.com/user-attachments/assets/84892f23-59d9-4a8f-b604-045d330e9f16" />

***

### Architecture Diagram (N-Tier)
* **Description:** This diagram illustrates the **N-Layer Architecture** of the system, separating concerns into Presentation (Web/Mobile), Logic (API Middleware), and Data layers.
* **Purpose:** It ensures a modular structure that supports high maintainability and independent scaling of services.

## Diagram-General-System-Architecture
![Architecture](images/Diagram-General-System-Architecture.png)

***

### Class Diagram
* **Description:** This diagram defines the internal structure of the system by detailing the attributes and methods of each class, such as **User, Reservation, Zone, and Vehicle**, as well as their inheritance and association relationships.
* **Purpose:** It serves as the primary blueprint for the **Implementation Phase**, guiding the construction of the Backend (Node.js/Java) and ensuring that the business logic follows Object-Oriented Programming (OOP) principles.

## Class-Diagram
<img width="1181" height="831" alt="Class Diagram" src="https://github.com/user-attachments/assets/6fef9318-463d-4ba2-908a-0f4c3a0b4665" />

***

### Component Diagram
* **Description:** Breaks down the system into functional modules such as the **Auth Module, Reservation Manager,** and **Payment Gateway**.
* **Purpose:** Provides a high-level view of how internal software components interact to fulfill functional requirements.

## Components-Diagram
![Components Diagram](images/Components-Diagram.jpeg)


