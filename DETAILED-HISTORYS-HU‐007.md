DETAILED HISTORIES | DESCRIPTION
|------|------------|
Name | Digital fine generation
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