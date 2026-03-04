
DETAILED HISTORIES | DESCRIPTION
-- | --
Name | Start parking time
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