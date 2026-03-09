DETAILED HISTORIES | DESCRIPTION
|------|------------|
Name | Digital fine generation
Description | As a traffic officer, I want to issue a digital ticket when a vehicle is expired, in order to enforce municipal regulations
Acceptance Criteria – Success Stories | The license plate field is mandatory.- Mandatory selection of the parking zone.- Display the amount to be paid per hour or per day.- Allow users to choose how many hours or days they want to park.- Calculate the amount automatically.- Confirm payment automatically.- Generate a payment receipt after completing the above steps.
Acceptance Criteria – Error Cases |  If the license plate field is empty, display a message stating that the license plate is mandatory.- If no zone is selected, display “You must select a parking zone.”- If the payment fails, display: “Payment error, please try again.”- Do not allow the user to continue if there are empty mandatory fields.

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