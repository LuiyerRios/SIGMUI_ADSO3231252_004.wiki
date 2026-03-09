|Name|User sign in|
|----|------------|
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
|Verifiable|You can test with correct and incorrect credentials, lockout after 5 attempts, session expiration, and password recovery.|