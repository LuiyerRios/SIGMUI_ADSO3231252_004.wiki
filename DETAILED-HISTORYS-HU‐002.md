|Name|User sign in|
|----|------------|
|Description|As a driver, I want to log in with my email and password to access my active parking spots.|
|Acceptance criteria|The system must validate credentials,If they are incorrect, display an error message,Allow password recovery,Keep sessions active during continuous use.
|Error Cases|- User: If the user enters an incorrect password 5 times in a row, the system must lock the account for 15 minutes for security reasons.- User: If the email address entered does not exist in the system when attempting to recover a password, display: “There is no account associated with this email address.”- System: If the authentication service does not respond, display: “Error connecting to the security server. Please try again later.”-System: If the session expires due to inactivity but the user attempts to perform an action, the system should redirect them to the login page with the message: “Your session has expired. Please log in again.”
|Mockups||

Revisión

|Criterio|Comentario|
|----|------------|
|Complete|The story covers scenarios of success and failure, including email validation, password, license plate, duplicate mail, mail delivery failures, and database errors. It clearly defines mandatory entries and business rules.|
|Consistent|There is no contradiction with the other stories. It is consistent with HU-002 (login) and with the parking stories that require an authenticated user and registered license plate.|
|Negotiable|It allows you to discuss technical details such as license plate validation methods, email delivery services, password encryption, or complexity rules, without changing the main objective.|
|Valuable|It is essential for the business, as it allows users to access the system and use the blue zone service. Without registration, there is no revenue generation.|
|Esteemed|The requirements are clearly defined (form, validations, persistence, and confirmation), which allows for estimating effort in frontend, backend, and database.|
|Small|It is specific enough to be developed in a sprint. If deemed necessary, sending mail could be split off as a separate technical task.|
|Verifiable|It can be objectively validated through testing: format validation, duplicate email blocking, minimum password length, successful registration, and defined error handling.|