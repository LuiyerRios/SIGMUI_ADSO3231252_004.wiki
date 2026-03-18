# Users History

## Index
- [HU-001 - User sign up](#hu-001---user-sign-up)
- [HU-002 - User sign in](#hu-002---user-sign-in)
- [HU-003 - Display of available areas](#hu-003---display-of-available-areas)
- [HU-004 - Start parking time](#hu-004---start-parking-time)
- [HU-005 - Parking time extension](#hu-005---parking-time-extension)
- [HU-006 - Verification by transit agent](#hu-006---verification-by-transit-agent)
- [HU-007 - Digital fine generation](#hu-007---digital-fine-generation)
- [HU-008 - Municipal administrative dashboard](#hu-008---municipal-administrative-dashboard)

---

## Summary

| HISTORY | DESCRIPTION | RESPONSIBLE |
|--------|------------|-------------|
| [HU-001](#hu-001---user-sign-up) | User sign up | Maicol Ocampo |
| [HU-002](#hu-002---user-sign-in) | User sign in | Maicol Ocampo |
| [HU-003](#hu-003---display-of-available-areas) | Display of available areas | Maicol Ocampo |
| [HU-004](#hu-004---start-parking-time) | Start parking time | Juan Villota |
| [HU-005](#hu-005---parking-time-extension) | Parking time extension | Juan Villota |
| [HU-006](#hu-006---verification-by-transit-agent) | Verification by transit agent | Juan Villota |
| [HU-007](#hu-007---digital-fine-generation) | Digital fine generation | Juan Villota |
| [HU-008](#hu-008---municipal-administrative-dashboard) | Municipal administrative dashboard | Maicol Ocampo |

---


***

|Name|User sign up|
--|--
|Users History| HU-001
|Description|As a driver, I want to register in the system with my basic information and license plate number so that I can use the blue zone service.
|Acceptance criteria|-The user must enter their name, email address, andpassword.-The email address cannot be empty and must be in a valid format.-The password must be at least 8 characters long.-The user must register at least one valid license plate.-The system must validate the license plate format.-Duplicate email addresses are not allowed.-The system must send a registration confirmation.|
|Error cases|- User: If the email already exists, the system should prevent registration and display: “Thisemail is already linked to an account.” -User: If the license plate does not comply with the regional format (e.g.,AAA123), display: “License plate format not recognized.”- System: If the email delivery service fails, the system should automatically retry or display a message: “Registration successful, but there was a problem sending the confirmation email. Please try again later.”-System: If the database crashes during the process, display: “We were unable to process your registration at this time. Please try again in a few minutes.”|
|Mockups||


Review

|Criterion|Comment|
|------|------------|
|Complete|The story covers scenarios of success and failure, including email validation, password, license plate, duplicate mail, mail delivery failures, and database errors. It clearly defines mandatory entries and business rules.|
|Consistent|There is no contradiction with the other stories. It is consistent with HU-002 (login) and with the parking stories that require an authenticated user and registered license plate.|
|Negotiable|It allows you to discuss technical details such as license plate validation methods, email delivery services, password encryption, or complexity rules, without changing the main objective.|
|valuable|It is essential for the business, as it allows users to access the system and use the blue zone service. Without registration, there is no revenue generation.|
|esteemed|The requirements are clearly defined (form, validations, persistence, and confirmation), which allows for estimating effort in frontend, backend, and database.|
|small|It is specific enough to be developed in a sprint. If deemed necessary, sending mail could be split off as a separate technical task.|
|Testable|It can be objectively validated through testing: format validation, duplicate email blocking, minimum password length, successful registration, and defined error handling.|
Autor | Maicol Ocampo Ortiz

***

|Name|User sign in|
--|--
|Users History| HU-002
|Description|As a driver, I want to log in with my email and password to access my active parking spots.|
|Acceptance criteria|The system must validate credentials,If they are incorrect, display an error message,Allow password recovery,Keep sessions active during continuous use.
|Error Cases|- User: If the user enters an incorrect password 5 times in a row, the system must lock the account for 15 minutes for security reasons.- User: If the email address entered does not exist in the system when attempting to recover a password, display: “There is no account associated with this email address.”- System: If the authentication service does not respond, display: “Error connecting to the security server. Please try again later.”-System: If the session expires due to inactivity but the user attempts to perform an action, the system should redirect them to the login page with the message: “Your session has expired. Please log in again.”
|Mockups||

Revisión

|Criterio|Comentario|
|----|------------|
|Complete|Includes credential validation, password recovery, lockout after failed attempts, session management, and system errors. Covers both success and failure scenarios.|
|Consistent|It is consistent with HU-001, as it depends on previously registered users. It does not contradict any system rules.|
|Negotiable|Allows you to technically define the authentication mechanism (JWT, sessions, OAuth), lockout time, and session duration without affecting the main purpose.|
|Valuable|Allows users to access their active parking spaces, which is essential for using the service. Ensures security and access control.|
|Esteemed|The criteria are clearly defined, facilitating implementation estimates for authentication, session control, and password recovery.|
|Small|It is a specific and manageable feature within a sprint.|
|Testable|You can test with correct and incorrect credentials, lockout after 5 attempts, session expiration, and password recovery.|
Autor | Maicol Ocampo Ortiz

***

|Name|Display of available areas|
--|--
|Users History| HU-003
|Description|As a driver, I want to see the available blue zones on a map so I can decide where to park.|
|Acceptance criteria|Display map with defined areas, Indicate estimated occupancy (High, Medium, Low), Allow selection of area to view rates, Update availability in real time.|
|Erros cases|-User: If the user has GPS disabled, the system should display a warning: “To view nearby areas, please enable your location” and center the map on a generic point in the city.  -System: If the Maps API fails to load, the system should display a message: “The map could not be loaded. Check your internet connection.” -System: If the real-time availability service fails, the zones should be displayed in gray with the message: “Occupancy information temporarily unavailable.”   -System: If the user is in an area without Blue Zone coverage, display a marker or warning: “There are no parking zones enabled at your current location.”|
|Mockups|Interactive mapa interactivo|


Review


|Criterion|Comment|
|----|------------|
|Complete|Define map display, occupancy levels, rate queries, real-time updates, and multiple error cases (GPS, API, coverage, real-time service).|
|Consistent|It is consistent with HU-004 (Start parking time), as the user needs to view zones before starting parking.|
|Negotiable|The map technology (Google Maps, OpenStreetMap), update frequency, and how occupancy is displayed can be discussed without affecting the objective.|
|Valuable|It allows users to make informed decisions about where to park, improving the experience and optimizing occupancy in areas.|
|Esteemed|The scope is well defined: integration with map APIs, occupancy service, and rate visualization. This facilitates technical estimation.|
|Small|It can be developed in a sprint. If it grows in complexity, the real-time update could be split off as a later enhancement.|
|Testable|It can be validated by checking map loading, correct display of areas, occupancy updates, and response to defined failures.|
Autor | Maicol Ocampo Ortiz

***

Name|Start parking time
-- | --
|Users History| HU-004
Description | As a driver, I want to start the parking time, enter my license plate number, and select the zone to park legally and safely on the street.
Acceptance Criteria – Success Stories | The license plate field is mandatory.- Mandatory selection of the parking zone.- Display the amount to be paid per hour or per day.- Allow users to choose how many hours or days they want to park.- Calculate the amount automatically.- Confirm payment automatically.- Generate a payment receipt after completing the above steps.
Acceptance Criteria – Error Cases |  If the license plate field is empty, display a message stating that the license plate is mandatory.- If no zone is selected, display “You must select a parking zone.”- If the payment fails, display: “Payment error, please try again.”- Do not allow the user to continue if there are empty mandatory fields.
|Mockups|


Review


|Complete|The story clearly defines the actor (driver), action (start parking), business rules, validations, and receipt generation. It includes success and error cases|
|------|------------|
|Consistent|It is consistent with the overall flow of the parking system and does not contradict other stories|
|Negotiable|You can adjust the calculation method (by hours/days), payment method, or receipt format without affecting the main objective|
|Valuable|It provides direct value to users by allowing them to park legally and to the municipality by generating revenue|
|Estimable|It has a defined scope (form, calculation, payment, and receipt), which allows for estimating the time and technical effort required|
|Small|It is sufficiently limited to be developed in a sprint. It does not include complex external functionalities|
|Testable|Acceptance criteria make it easy to validate functionality through functional and validation testing|
|Autor|Juan Esteban Villota Zapata|

***

DETAILED HISTORIES | DESCRIPTION
|------|------------|
Name | Parking Time Extension
|Users History| HU-005
Description | As a driver, I want to extend the parking time before it expires in order to avoid fines.
Acceptance Criteria – Success Stories | The system must display the “Extend Time” button if the parking session is active. – Allow users to add additional time. – Recalculate the additional value automatically. – Confirm payment before applying the extension. – Update the new expiration time correctly.
Acceptance Criteria – Error Cases | The extension button will not be available if the parking has already expired. – Zone configuration does not allow extensions. – Error calculating the additional value. – Failure in rate rules. – Error connecting to the rate service.
Mockups | 

REVIEW


Complete | Clearly describe the need to extend time, conditions for enabling the button, and error handling.
|------|------------|
Consistent | It is consistent with HU-004, as it depends on an active parking session that has already been initiated.
Negotiable | Extension rules (time limits, fees, conditions) can be adjusted without changing the main objective.
Valuable | Reduce fines and improve the user experience by allowing flexibility.
Estimable | The scope is defined (button, additional calculation, time update, and payment).
Small | It is a specific and complementary feature, suitable for an independent sprint.
Testable | It can be validated by verifying time updates, correct calculations, and restrictions when expired.
Autor | Juan Esteban Villota Zapata

***

DETAILED HISTORIES | DESCRIPTION
-- | --
Name | Verification by transit agent
|Users History| HU-006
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


***

DETAILED HISTORIES | DESCRIPTION
|------|------------|
Name | Digital fine generation
|Users History| HU-007
Description | As a traffic officer, I want to issue a digital ticket when a vehicle is expired, in order to enforce municipal regulations
Acceptance Criteria – Success Stories | Only allow fines if status is “Overdue.” - Generate unique violation number - Record date, time, and location - Send notification to user if registered - Save fine in system history
Acceptance Criteria – Error Cases |  Attempt to issue a ticket when the status is not “Expired” The vehicle status is Active The status is Unregistered The status is invalid or unrecognized The status changed while the officer was generating the ticket - Error generating unique violation number Failure in numbering service Number collision (duplicate) Database error. Concurrency issues (two fines at the same time) - Error saving fine to history Database failure Write error History service unavailable Timeout when persisting information
Mockups |

REVIEW


Complete | It includes conditions for generation, storage, unique numbering, and notification, as well as multiple error cases.
|------|------------|
Consistent | It correctly relies on HU-006 to validate the status before generating the fine.
Negotiable | Rules for numbering, notification, or formatting of the summons can be adjusted.
Valuable | It generates legal control and regulatory compliance, as well as municipal revenue.
Estimable | It has clear functionalities: status validation, unique number generation, and storage.
Small | It focuses solely on the digital generation of fines.
Testable | It can be validated by verifying that it is only generated with the status “Expired” and that the number is unique
Autor | Juan Esteban Villota Zapata


***

|Name|Municipal administrative dashboard|
--|--
|Users History| HU-008
|Description|As a municipal administrator, I want to see occupancy and revenue statistics by area to evaluate the system's performance.|
|Acceptance criteria|Display daily, weekly, and monthly revenue. - Display average occupancy by zone. - Allow filtering by date.- Export report in PDF or Excel format.|
|Error Cases|Error displaying daily, weekly, or monthly income. No data exists for the selected period Error in calculating average occupancy by zone. Incomplete data on arrivals/departures. Incorrect calculation formula.Performance issues Query too heavy Slow or frozen system Error due to high memory consumption.|
|Mockups|Web panel with graphs and filters.|

Review

|Criterion|Comment|
|----|------------|
|Complete|Define specific metrics (revenue, occupancy, filters, and export) with possible system errors.|
|Consistent|It is consistent with operational histories, as it uses the data generated by them.|
|Negotiable|Indicators, export formats, or graphical displays can be adjusted.|
|Valuable|Enables strategic decision-making based on real data.|
|Estemed|The scope includes reports, filters, and exporting, which facilitates technical planning.|
|Small|It can be divided into modules (graphs, filters, export) if required, but it is manageable.|
|Testable|You can validate by comparing results with stored data and verifying correct exports.|
Autor | Maicol Ocampo Ortiz