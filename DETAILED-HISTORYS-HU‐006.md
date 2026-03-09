DETAILED HISTORIES | DESCRIPTION
-- | --
Name | Verification by transit agent
Description | As a traffic officer, I want to check a vehicle's license plate to verify if it has an active payment
Acceptance Criteria – Success Stories | Allow entry or scan license plate - Display status: Active / Expired / Not registered - Display start and expiration times - Record query in the system
Acceptance Criteria – Error Cases |  Error when entering the license plate manually. The license plate contains invalid characters.  Empty field. Blank spaces at the beginning or end. Use of special characters not allowed - Connection error when checking status. Internet connection lost. Server timeout. Query service unavailable. Backend error 500- Error displaying start and end times Dates are not in a valid format Incorrect time zone End date is earlier than start date Date fields are empty

Mockups | 


Review


|Complete|Clearly define the actor (traffic officer), action (check license plate), and expected results with detailed error handling|
|------|------------|
|Consistent|It integrates correctly with payment and parking status histories|
|Negotiable|The query method (manual or scan) can be modified without affecting the purpose.|
|Valuable|Enables effective control and monitoring of the parking system|
|Estimable|The scope is well defined (consultation, viewing, and registration)|
|Small|It is a specific functionality that does not depend on additional complex modules|
|Testable|You can test with different statuses (Active, Expired, Not registered) and format validations|
|Autor|Juan Esteban Villota Zapata|