#  🦀 The Krusty Krab B.O.S.S.
## Frontend API

Method | Route | Description
-- | -- | --
GET | / | Displays the home page.
GET | /menu | Displays the menu categories.
GET | /menu/:id | Displays details of a specific menu category.
GET | /menu-items/:id | Displays a specific menu item.
GET | /orders | Displays a list of all orders.
GET | /orders/:id | Displays details of a specific order.
POST | /orders | Submits a new order.
PUT | /orders/:id | Updates an existing order.
DELETE | /orders/:id | Cancels or deletes an order.
GET | /employees | Displays the employee management page.
GET | /employees/:id | Displays details of a specific employee.
POST | /employees | Adds a new employee.
PUT | /employees/:id | Updates an employee’s information.
DELETE | /employees/:id | Removes an employee from the system.
GET | /inventory | Displays inventory tracking.
POST | /inventory | Adds a new inventory item.
PUT | /inventory/:id | Updates an inventory item’s stock.
DELETE | /inventory/:id | Deletes an inventory item.
GET | /vendors | Displays vendor payment tracking.
POST | /vendors | Adds a new vendor payment record.
GET | /timecards | Displays timecard records for employees.
POST | /timecards | Adds a new timecard entry.
GET | /training | Displays training and certification records.