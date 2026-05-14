
## User History

| HISTORY | DESCRIPTION | RESPONSIBLE |
|--------|------------|-------------|
| [HU-001](#hu-001---user-sign-up) | User sign up | @Sebas923 |
| [HU-002](#hu-002---user-sign-in) | User sign in | @LuiyerRiosB_30 |
| [HU-003](#hu-003---display-of-available-areas) | Display of available areas | @LuiyerRiosB_30 |
| [HU-004](#hu-004---start-parking-time) | Start parking time | @jhoansebastiantapasco9-blip |
| [HU-005](#hu-005---parking-time-extension) | Parking time extension | @jhoansebastiantapasco9-blip |
| [HU-006](#hu-006---verification-by-transit-agent) | Verification by transit agent | @Sebas923  |
| [HU-007](#hu-007---digital-fine-generation) | Digital fine generation | @Michael717-dot |
| [HU-008](#hu-008---municipal-administrative-dashboard) | Municipal administrative dashboard | @Michael717-dot |
| [HU-009](#hu-009---Forgot-your-password) | Forgot your password |@JuanVillota03|
| [HU-010](#hu-010---Administrative-Parking-Menu) | Administrative Parking Menu |@JuanVillota03|
| [HU-011](#hu-011---Help-option-menu) | Help Option Menu |@LuiyerRiosB_30|
| [HU-012](#hu-011---Verify-Email) | Verify Email |@LuiyerRiosB_30|
---



***

## HU-001 - User sign up
|Name|User sign up|
--|--
|Users History| HU-001
|Description|As a driver, I want to register in the system with my basic information and license plate number so that I can use the blue zone service.
|Acceptance criteria|-The user must enter their name, email address, and password<br> -The email address cannot be empty.<br>-The password must be at least 8 characters long.<br>-The user must register at least one valid license plate.<br>-The system must validate the license plate format.<br>-Duplicate email addresses are not allowed.<br>-The system must send a registration confirmation.|
|Error cases|- User: If the email already exists, the system should prevent registration and display: “Thisemail is already linked to an account.”<br> -User: If the license plate does not comply with the regional format (e.g.,AAA123), display: “License plate format not recognized.”<br>- System: If the email delivery service fails, the system should automatically retry or display a message: “Registration successful, but there was a problem sending the confirmation email. Please try again later.”<br>-System: If the database crashes during the process, display: “We were unable to process your registration at this time. Please try again in a few minutes.”|
| Mockups | <img width="398" height="348" alt="Captura de pantalla 2026-04-28 051617" src="https://github.com/user-attachments/assets/1d5ac37b-eb90-43eb-bda2-b35ea7e260c5" /> |
|Mockups mobile | <img width="279" height="612" alt="imagen" src="https://github.com/user-attachments/assets/b627440e-17cd-4c14-a482-fb82af23c10e" />|
|Autor | @sebas923|

### Review

|Criterion|Comment|
|------|------------|
|Complete||
|Consistent||
|Negotiable||
|valuable||
|esteemed||
|small||
|Testable||


***

## HU-002 - User sign in
|Name|User sign in|
--|--
|Users History| HU-002
|Description|As a driver, I want to log in with my email and password to access my active parking spots.|
|Acceptance criteria|The system must validate credentials,If they are incorrect, display an error message,Allow password recovery,Keep sessions active during continuous use.
|Error Cases|- User: If the user enters an incorrect password 5 times in a row, the system must lock the account for 15 minutes for security reasons.<br>- User: If the email address entered does not exist in the system when attempting to recover a password, display: “There is no account associated with this email address.”<br>- System: If the authentication service does not respond, display: “Error connecting to the security server. Please try again later.”<br>-System: If the session expires due to inactivity but the user attempts to perform an action, the system should redirect them to the login page with the message: “Your sess
|Mockups| <img width="611" height="484" alt="Captura de pantalla 2026-04-28 051826" src="https://github.com/user-attachments/assets/d47b4d56-b529-4534-99e0-d5955440bfd9" /> | 
|Mockups mobile| <img width="276" height="603" alt="imagen" src="https://github.com/user-attachments/assets/612c4b64-e8d0-4f8d-9d8e-a49d9955330b" /> |
|Autor | @LuiyerRiosB_30|

### Review

|Criterio|Comentario|
|----|------------|
|Complete||
|Consistent||
|Negotiable||
|Valuable||
|Esteemed||
|Small||
|Testable||


***
## HU-003 - Display of available areas
|Name|Display of available areas|
--|--
|Users History| HU-003
|Description|As a driver, I want to see the available blue zones on a map so I can decide where to park.|
|Acceptance criteria|Display map with defined areas, Indicate estimated occupancy (High, Medium, Low), Allow selection of area to view rates, Update availability in real time.|
|Erros cases|-User: If the user has GPS disabled, the system should display a warning: “To view nearby areas, please enable your location” and center the map on a generic point in the city.<br>-System: If the Maps API fails to load, the system should display a message: “The map could not be loaded. Check your internet connection.”<br>-System: If the real-time availability service fails, the zones should be displayed in gray with the message: “Occupancy information temporarily unavailable.”<br>-System: If the user is in an area without Blue Zone coverage, display a marker or warning: “There are no parking zones enabled at your current location.”|
|Mockups| <img width="591" height="502" alt="Captura de pantalla 2026-04-28 051920" src="https://github.com/user-attachments/assets/5b8ac2b6-a8a3-4607-89e8-659c2f022ba0" /> |
|Mockups mobile| <img width="270" height="605" alt="imagen" src="https://github.com/user-attachments/assets/937bdd61-ce30-4d43-bd71-5d8ae6fa9561" />|
|Autor |@LuiyerRiosB_30|

### Review

|Criterion|Comment|
|----|------------|
|Complete||
|Consistent||
|Negotiable||
|Valuable||
|Esteemed||
|Small||
|Testable||


***
## HU-004 - Start parking time
Name|Start parking time
-- | --
|Users History| HU-004
Description | As a driver, I want to start the parking time, enter my license plate number, and select the zone to park legally and safely on the street.
Acceptance Criteria – Success Stories |-The license plate field is mandatory <br> -Mandatory selection of the parking zone <br> -Display the amount to be paid per hour or per day <br> -Allow users to choose how many hours or days they want to park <br>-Calculate the amount automatically <br> -Confirm payment automatically <br> -Generate a payment receipt after completing the above steps users will be able to download their receipt in PDF format
Acceptance Criteria – Error Cases | -If the license plate field is empty, display a message stating that the license plate is mandatory <br> - If no zone is selected, display “You must select a parking zone” <br> -If the payment fails, display: “Payment error, please try again” <br> - Do not allow the user to continue if there are empty mandatory fields|
|Mockups| <img width="548" height="457" alt="Captura de pantalla 2026-04-28 054657" src="https://github.com/user-attachments/assets/46cab8c3-ec4a-45ff-9034-dd6e528d1c54" />|
|Mockups mobile| <img width="228" height="508" alt="imagen" src="https://github.com/user-attachments/assets/96c43e69-7997-46a9-aa4f-53ab94411591" /> |
|Autor|@Jhoansebastiantapasco-9-blip|

### Review

|Criterion|Comment|
|------|------------|
|Complete||
|Consistent||
|Negotiable||
|Valuable||
|Estimable||
|Small||
|Testable||


***
## HU-005 - Parking time extension
DETAILED HISTORIES |Parking Time Extension 
|------|------------|
|Users History| HU-005
Description | As a driver, I want to extend the parking time before it expires in order to avoid fines.
Acceptance Criteria – Success Stories |-The system must display the “Extend Time” button if the parking session is active <br> -Allow users to add additional time <br> -Recalculate the additional value automatically <br> - Confirm payment before applying the extension <br> -Update the new expiration time correctly
Acceptance
 Criteria – Error Cases |-The extension button will not be available if the parking has already expired <br> -Zone configuration does not allow extensions <br> -Error calculating the additional value <br> -Failure in rate rules <br> - Error connecting to the rate service.
|Mockups | <img width="544" height="459" alt="Captura de pantalla 2026-04-28 054741" src="https://github.com/user-attachments/assets/632b7a4d-0b5e-4eca-ad57-bbed269144c4" /> |
|Mockup mobile | <img width="223" height="497" alt="Captura de pantalla 2026-04-28 054813" src="https://github.com/user-attachments/assets/039b98c0-6e81-405e-8a57-497ba3cec36a" />|
|Autor |@Jhoansebastiantapasco-9-blip| 

### Review

|Criterion|Comment|
|------|------------|
Complete || 
Consistent ||
Negotiable ||
Valuable ||
Estimable || 
Small ||
Testable ||


***

## HU-006 - Verification by transit agent
DETAILED HISTORIES | Verification by transit agent
-- | -- 
|Users History| HU-006
Description | As a traffic officer, I want to check a vehicle's license plate to verify if it has an active payment
Acceptance Criteria – Success Stories |-The traffic officer will entry the license plate number <br> -Display status: Active / Expired / Not registered <br> -Display start and expiration times
Acceptance Criteria – Error Cases |-Error when entering the license plate manually The license plate contains invalid characters. -Empty field Blank spaces at the beginning or end. <br> -Use of special characters not allowed <br> -Connection error when checking status <br> -Internet connection lost Server timeout <br> -Query service unavailable Backend error 500<br> -Error displaying start and end times Dates are not in a valid format Incorrect time zone End date is earlier than start date Date fields are empty
|Mockups | <img width="446" height="410" alt="Captura de pantalla 2026-04-28 042142" src="https://github.com/user-attachments/assets/56d662ef-0d3a-4007-b325-3fda017ca041" /> |
|Mockups mobile| <img width="280" height="620" alt="imagen" src="https://github.com/user-attachments/assets/7dc5dfa9-4466-41d8-97b9-014bf75fcaa1" />|
|Autor|@sebas923|

### Review

|Criterion|Comment|
|------|------------|
|Complete||
|Consistent||
|Negotiable||
|Valuable||
|Estimable||
|Small||
|Testable||



***
## HU-007 - Digital fine generation
DETAILED HISTORIES | DESCRIPTION
|------|------------|
Name | Digital fine generation
|Users History| HU-007
Description | As a traffic officer, I want to issue a digital ticket when a vehicle is expired, in order to enforce municipal regulations
Acceptance Criteria – Success Stories | -Only allow fines if status is “Expired” <br> -Generate unique violation number <br> -Record date, time, and location <br> -Save fine in system history
Acceptance Criteria – Error Cases | -Attempt to issue a ticket when the status is not “Expired” The vehicle status is Active The status is Unregistered The status is invalid or unrecognized The status changed while the officer was generating the ticket <br> -Error generating unique violation number Failure in numbering service Number collision (duplicate) Database error. <br> -Concurrency issues (two fines at the same time) <br> -Error saving fine to history Database failure Write error History service unavailable Timeout when persisting information
|Mockups | <img width="448" height="374" alt="imagen" src="https://github.com/user-attachments/assets/83eff0a5-d13d-44b4-b988-8d6deed22121" /> |
|Mockup mobile | <img width="244" height="542" alt="Captura de pantalla 2026-04-28 055720" src="https://github.com/user-attachments/assets/4c6ecf36-b851-484f-be05-dd5e5a835b8f" /> |
|Autor |@Michael717-dot|

### Review

|Criterion|Comment|
|------|------------|
Complete ||
Consistent || 
Negotiable || 
Valuable || 
Estimable || 
Small || 
Testable || 



***
## HU-008 - Municipal administrative dashboard
|Name|Municipal administrative dashboard|
--|--
|Users History| HU-008
|Description|As a municipal administrator, I want to see occupancy and revenue statistics by area to evaluate the system's performance.|
|Acceptance criteria|- Allow filtering by date, being able to observe the percentage of occupation of ground, medium and high floor.<br>- Export report in PDF or Excel format.|
|Error Cases|-No data exists for the selected period.<br>-Incomplete data on arrivals/departures.<br>-Performance issues Query too heavy Slow or frozen system.|
|Mockups|<img width="866" height="476" alt="Captura de pantalla 2026-04-27 160020" src="https://github.com/user-attachments/assets/76ff9bd9-5187-4a0c-95f6-33fa9dada7a7" />|
|Mockup mobile|<img width="443" height="765" alt="Captura de pantalla 2026-04-27 154921" src="https://github.com/user-attachments/assets/05f4f761-4659-491c-9728-2e481806af1d" />|
|Autor |@Michael717-dot|

### Review

|Criterion|Comment|
|----|------------|
|Complete||
|Consistent||
|Negotiable||
|Valuable||
|Estemed||
|Small||
|Testable||


***
## HU-009 - Forgot your password
|Name|Forgot your password|
--|--
|Users History| HU-009
|Description|If a user forgets their password, they can access the password recovery option. The system will ask for their registered email address and send a verification link or code. The user will then need to verify their identity and can set a new password to regain access to the platform|
|Acceptance criteria|-The system must allow the user to enter their email address<br> -The system must validate if the email is registered <br> -A recovery link or code must be sent to the email<br> -The user must be able to access the link or enter the code<br> -The system must allow the user to create a new password<br> -The new password must meet security requirements<br> -The system must confirm that the password was successfully changed<br>|
|Error Cases|-The entered email is not registered in the system<br> -The user does not correctly complete the email field<br> -The recovery link has expired<br> -The verification code is incorrect<br> -The new password does not meet the required criteria<br> -Failure in sending the recovery email<br>|
|Mockups|<img width="477" height="402" alt="imagen" src="https://github.com/user-attachments/assets/6f40f51e-aaf9-425f-bf89-0dc10f6006cd" />|
|Mockups Mobile| <img width="245" height="540" alt="Captura de pantalla 2026-04-28 060405" src="https://github.com/user-attachments/assets/2f4d2599-0b3b-49c2-b104-bea37171b1d5" /> |
|Autor |@JuanVillota03|

### Review

|Criterion|Comment|
|----|------------|
|Complete||
|Consistent||
|Negotiable||
|Valuable||
|Estemed||
|Small||
|Testable||

## HU-010 - Administrative Parking Menu

| Name | Administrative Parking Menu |
|------|-----------------------------|
| Users History | HU-010 |
| Description | As an administrator, I want to access an administrative parking menu so that I can manage parking spaces, users, and system settings efficiently within the platform. |
| Acceptance criteria | - The system must allow access only to users with administrator role<br>- The system must display the administrative menu after login<br>- The menu must include options to manage parking spaces<br>- The menu must include options to manage users<br>- The menu must allow viewing parking status (occupied/available)<br>- The system must allow updating parking information<br>- The system must reflect changes in real time or after refresh<br>- The administrator must be able to navigate easily between options |
| Error Cases | - A non-admin user tries to access the administrative menu<br>- The administrative menu fails to load<br>- The system cannot retrieve parking data<br>- Connection or server error occurs<br>- Unauthorized access attempt detected<br>- Changes cannot be saved due to system failure |
| Mockups | <img width="443" height="374" alt="imagen" src="https://github.com/user-attachments/assets/d53b0dfa-2746-4b93-904c-4f9572bb6809" /> |
|Mockups mobile| <img width="245" height="539" alt="imagen" src="https://github.com/user-attachments/assets/43782489-6037-4ca3-bb48-3d033f0329ac" /> |
| Author |@JuanVillota03|

### Review

| Criterion | Comment |
|----------|---------|
| Complete |
| Consistent | 
| Negotiable | 
| Valuable |
| Estimated |
| Small |
| Testable |

## HU-011 - Help option menu

| Name | Help option menu |
|------|-----------------------------|
| Users History | HU-011 |
| Description | The user selects and clicks the “Help” option, which redirects them to a page where they can submit a report about any issues they're experiencing; they will then receive a response via the in-app inbox. |
| Acceptance criteria | - The system must display a visible “Help” option/button within the application's navigation or menu.<br>-When the user clicks the “Help” option, the system must redirect them to the Help/Support page.<br>- The Help page must include a form or input area where the user can describe and submit their issue/report.<br>- The Help page must include a form or input area where the user can describe and submit their issue/report.<br>- Once submitted, the system must display a confirmation message indicating that the report was sent successfully.<br>- The submitted report must be stored/processed so support staff can review it. <br>- The user must receive the support response through the in-app inbox/message center.<br>-The user must receive the support response through the in-app inbox/message center. |
| Error Cases | - If the user loses connection while submitting a help request, the system must inform the user that the request could not be sent due to connectivity issues.<br>-If the user attempts to access the inbox but support responses cannot be retrieved, the system must notify the user that messages are currently unavailable.<br>- If the Help page cannot be loaded after clicking the Help option, the system must display an error message indicating that the page is temporarily unavailable.<br>- If the report cannot be submitted due to a system/server error, the system must notify the user that the submission failed and prompt them to try again later<br>- If the user enters invalid data in any required field (e.g., unsupported characters or exceeding text limits), the system must display a validation error and prevent submission.<br>- If the user attempts to submit the help form without completing the required fields, the system must display an error message indicating that all mandatory fields must be filled. |
| Mockups | <img width="609" height="515" alt="imagen" src="https://github.com/user-attachments/assets/439f8d7e-47c6-4a41-83b8-897bb6698517" /> |
|Mockups mobile| <img width="242" height="541" alt="imagen" src="https://github.com/user-attachments/assets/9585e7b6-77b1-492a-8950-93a9d9a46d62" /> |
| Author |@LuiyerRiosB_30|

### Review

| Criterion | Comment |
|----------|---------|
| Complete |
| Consistent | 
| Negotiable | 
| Valuable |
| Estimated |
| Small |
| Testable |

## HU-012 - Verify Email

| Field | Description |
|------|-------------|
| **Name** | Verify Email |
| **User Story ID** | HU-012 |
| **Description** | As an Administrator, I want users to validate their accounts via email so that I can corroborate that they are real accounts, reduce fraud or fake registrations, and obtain more accurate metrics on service usage and performance. |
| **Acceptance Criteria** | - The system automatically generates and sends a unique token to the email address after registration (HU-001).<br>- The system blocks full access to parking services until the user enters the 6-digit verification code.<br>- Upon entering the correct code, the system updates the account status to "Active/Verified".<br>- The token has a 10-minute expiration time for security purposes. |
| **Error Cases** | - Invalid Code: “Invalid verification code. Please try again.”<br>- Expired Code: “The code has expired. Please request a new one.”<br>- Sending Failure: “There was a problem sending the code. Please try again later.”<br>- Database Failure: “We were unable to process the verification. Please try again in a few minutes.” |
| **Mockups** | Pending |
| **Mobile Mockups** | Pending |
| **Author** | @LuiyerRiosB_30 |

### Review

| Criterion | Comment |
|----------|---------|
| Complete |
| Consistent | 
| Negotiable | 
| Valuable |
| Estimated |
| Small |
| Testable |