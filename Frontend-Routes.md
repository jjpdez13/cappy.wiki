#  🦀 The Krusty Krab B.O.S.S.
## Frontend Routes

| Method | Route                | Description                                       |
|--------|----------------------|---------------------------------------------------|
| GET    | `/`                  | Displays the Employee Sign Up page.               |
| GET    | `/menu`              | Displays the menu categories.                     |
| GET    | `/menu/:id`          | Displays details of a specific menu category.     |
| POST   | `/menu`              | Adds a new menu category.                         |
| PUT    | `/menu/:id`          | Updates an existing menu category.                |
| DELETE | `/menu/:id`          | Deletes a menu category.                          |
| GET    | `/menu-items`        | Displays all menu items.                          |
| GET    | `/menu-items/:id`    | Displays details of a specific menu item.         |
| POST   | `/menu-items`        | Adds a new menu item.                             |
| PUT    | `/menu-items/:id`    | Updates an existing menu item.                    |
| DELETE | `/menu-items/:id`    | Deletes a menu item.                              |
| GET    | `/orders`            | Displays a list of all orders.                    |
| GET    | `/orders/:id`        | Displays details of a specific order.             |
| POST   | `/orders`            | Submits a new order.                              |
| PUT    | `/orders/:id`        | Updates an existing order.                        |
| DELETE | `/orders/:id`        | Cancels or deletes an order.                      |
| GET    | `/order-items`       | Displays all order items.                         |
| GET    | `/order-items/:id`   | Displays details of a specific order item.        |
| POST   | `/order-items`       | Adds a new order item to an order.                |
| PUT    | `/order-items/:id`   | Updates an existing order item.                   |
| DELETE | `/order-items/:id`   | Removes an order item from an order.              |