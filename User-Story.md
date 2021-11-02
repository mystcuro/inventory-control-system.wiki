USER REGISTRATION
Front:
As a user I would like to register myself as a manager so that I can get access to inventory information

Back:
Scenario:
1. Unregistered users should see a sign up link
2. Unregistered users should get a registration form
3. A confirmation email should be sent upon registration
4. Unregistered user should be able to authenticate through email 

ADD VENDOR
Front: 
I would like to add a vendor to my inventory management system for the user.

Back:
1. An addVendor function is activated by the manager.
2. The addVendor form shows up to the manager.
3. The changes are then added to the system and confirmation is sent about adding new information in the database.

REMOVE VENDOR
Front:
The manager would like to remove a vendor from the database.

Back:
1. The manager selects the vendor which he wants to remove.
2. The system shows the correct list of vendors to choose from beforehand.
3. The system verifies the removal by the manager.
4. The manager can only do all of this by signing in the system using proper credentials.

ADD RECIPE
Front:
As a manager, I would like to add recipe to my inventory management system. 

Back:
Scenario:
1.    A "Create New Recipe” function pops up on the terminal of the manager
2.    The system displays a form to the manager requesting more information
3.    The manager updates any fixings to the recipe and the system acknowledges the changes and updates it to the database.

UPDATE RECIPE
Front: 
As a manager, I would like to update the former recipe to my inventory management system. 

Back:
Scenario:
1.    An “Update Recipe” function is displayed to the manager which enables him to choose a recipe to change along with a form with the list of ingredients in the recipe and comparing sum.
2.    The manager adds/eliminates ingredients to the recipe and completes the task by pressing on the completion button.
3.    The system affirms the changes and updates it to the database.

REMOVE RECIPE
Front:
As a manager, I would like to remove any recipe from my inventory management system.

Back:
Scenario:
1.    A list of the current recipes is shown to the manager upon pressing the “Remove Recipe” button.
2.    The manager decides which recipe to remove and selects it.
3.    The system seeks approval from the manager before deleting and the manager confirms his decision in affirmative/negative.
4.    The system accepts the decision and changes are made.

ADD OCCASION
Front: 
As a manager, I would like to add special occasion/event to my inventory management system.

Back:
Scenario:
1.    A form is displayed to the manager upon pressing the “Add occasion” function.
2.    The manager adds the name of the occasion and the corresponding date to the form.
3.    The manager selects which recipes will be used the most during those occasions and the system takes the data from the manager and calculates the list of ingredients required for those recipes.
4.    The system will request  “Check Threshold” .

UPADTE INVENTORY
Front: 
As a manager, I would like to update the inventory to my inventory management system.

Back:
Scenario:
1.	The manager receives a form upon pressing “Update inventory” button.
2.	If there is any update in the inventory list, the manager edits the form accordingly and saves the changes.
3.	The system acknowledges the system and updates the database.

CORRECT INVENTORY:
Front:
As a manage, I would like to correct my inventory to my inventory management system.

Back:
Scenario:
1.	After pressing the “Correct Inventory” button, the manager views a form with the list of all the ingredients along with their corresponding quantities. 
2.	If any correction is needed, the manager enters the value and presses the submit button, as a result the system calculates the errors and fixed amount of resources and determines the amount of ingredient used in each recipe.
3.	The system prints the list and the manager acknowledges that the inventory is correct.

CHECK THRESHOLD:
Front:
As a manager, I would like to check the threshold value of the ingredients and the predicted usage of them.

Back:
Scenario:
1.	The system compares the current and threshold values of the resources. A listing is created containing the ingredients under the threshold values as well as the predicted usage of the ingredients and is presented to the Manager.
2.	The manager presses the “Process Order” button to send out the orders.
3.	If the Manager presses Cancel, no orders are processed.

ADD INGREDIENT:
Front:
As a manager, I would like to add ingredients to my inventory.

Back:
Scenario:
1.	The program presents the form to the Manager by adding a new ingredient.
2.	The Manager includes the details of the ingredient including the vendor from whom the recipe was obtained. If the vendor is not currently part of the current data, the Manager must add a new vendor on the charge of using “Add Vendor”.
3.	 The manager then confirms the details of the ingredient and presses the “Add” button as a result the system is now making a new ingredient available to the Manager. 
