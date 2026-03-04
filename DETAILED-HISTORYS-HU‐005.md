DETAILED HISTORIES | DESCRIPTION
|------|------------|
Name | Parking Time Extension
Description | As a driver, I want to extend the parking time before it expires in order to avoid fines.
Acceptance Criteria – Success Stories | The system must display the “Extend Time” button if the parking session is active. – Allow users to add additional time. – Recalculate the additional value automatically. – Confirm payment before applying the extension. – Update the new expiration time correctly.
Acceptance Criteria – Error Cases | The extension button will not be available if the parking has already expired. – Zone configuration does not allow extensions. – Error calculating the additional value. – Failure in rate rules. – Error connecting to the rate service.
Mockups | Active parking status screen with extension option.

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