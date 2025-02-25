# The Krusty Krab B.O.S.S. Backend API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

---

## USER ROUTES

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: `/api/session/current`
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe"
      }
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: `/api/session/login`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.doe@example.com",
      "password": "securepassword"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe"
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: `/api/session/signup`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "username": "johndoe",
      "password": "securepassword"
      "confirmPassword": "securepassword"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe"
      }
    }
    ```

* Error Response: User already exists with the specified email or username
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists",
        "username": "User with that username already exists"
      }
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
        "password": "Password greater than four characters is required"
        "confirmPassword": "Passwords must match"
      }
    }
    ```
---
Here’s the backend routes documentation for Full CRUD operations on Menu (and Items) and Orders:

📌 Backend Routes Documentation (Full CRUD Only)

Base URL: /api

1️⃣ Menu Routes

Manage the restaurant’s menu categories and items.

📍 Get All Menu Categories
	•	Endpoint: GET /menu
	•	Description: Retrieves all menu categories.
	•	Response Example:

[
  {
    "id": 1,
    "name": "Burgers",
    "description": "Tasty underwater burgers"
  },
  {
    "id": 2,
    "name": "Drinks",
    "description": "Refreshing beverages"
  }
]



📍 Get Single Menu Category
	•	Endpoint: GET /menu/{id}
	•	Description: Retrieves details of a specific menu category.
	•	Response Example:

{
  "id": 1,
  "name": "Burgers",
  "description": "Tasty underwater burgers"
}



📍 Create a New Menu Category
	•	Endpoint: POST /menu
	•	Description: Adds a new menu category.
	•	Request Body Example:

{
  "name": "Specials",
  "description": "Limited time items"
}


	•	Response Example:

{
  "id": 3,
  "name": "Specials",
  "description": "Limited time items"
}



📍 Update a Menu Category
	•	Endpoint: PUT /menu/{id}
	•	Description: Updates an existing menu category.
	•	Request Body Example:

{
  "name": "Signature Burgers",
  "description": "Exclusive burger selection"
}


	•	Response Example:

{
  "id": 1,
  "name": "Signature Burgers",
  "description": "Exclusive burger selection"
}



📍 Delete a Menu Category
	•	Endpoint: DELETE /menu/{id}
	•	Description: Deletes a menu category.
	•	Response Example:

{ "message": "Menu category deleted successfully" }

2️⃣ Menu Items Routes

Manage individual menu items within categories.

📍 Get All Menu Items
	•	Endpoint: GET /menu-items
	•	Description: Retrieves all menu items.
	•	Response Example:

[
  {
    "id": 1,
    "menu_id": 1,
    "name": "Krabby Patty",
    "quantity": 1,
    "is_active": true
  },
  {
    "id": 2,
    "menu_id": 2,
    "name": "Kelp Shake",
    "quantity": 1,
    "is_active": true
  }
]



📍 Get Single Menu Item
	•	Endpoint: GET /menu-items/{id}
	•	Description: Retrieves details of a specific menu item.
	•	Response Example:

{
  "id": 1,
  "menu_id": 1,
  "name": "Krabby Patty",
  "quantity": 1,
  "is_active": true
}



📍 Create a New Menu Item
	•	Endpoint: POST /menu-items
	•	Description: Adds a new menu item to a category.
	•	Request Body Example:

{
  "menu_id": 1,
  "name": "Deluxe Krabby Patty",
  "quantity": 1,
  "is_active": true
}


	•	Response Example:

{
  "id": 3,
  "menu_id": 1,
  "name": "Deluxe Krabby Patty",
  "quantity": 1,
  "is_active": true
}



📍 Update a Menu Item
	•	Endpoint: PUT /menu-items/{id}
	•	Description: Updates an existing menu item.
	•	Request Body Example:

{
  "name": "Super Krabby Patty",
  "quantity": 1,
  "is_active": false
}


	•	Response Example:

{
  "id": 1,
  "menu_id": 1,
  "name": "Super Krabby Patty",
  "quantity": 1,
  "is_active": false
}



📍 Delete a Menu Item
	•	Endpoint: DELETE /menu-items/{id}
	•	Description: Deletes a menu item.
	•	Response Example:

{ "message": "Menu item deleted successfully" }

3️⃣ Orders Routes

Manage customer orders and their items.

📍 Get All Orders
	•	Endpoint: GET /orders
	•	Description: Retrieves all orders.
	•	Response Example:

[
  {
    "id": 1,
    "employee_id": 2,
    "krustomer_name": "Krustomer",
    "status": "pending",
    "total_price": 9.99,
    "order_date": "2025-02-25T12:00:00Z"
  }
]



📍 Get Single Order
	•	Endpoint: GET /orders/{id}
	•	Description: Retrieves details of a specific order.
	•	Response Example:

{
  "id": 1,
  "employee_id": 2,
  "krustomer_name": "Krustomer",
  "status": "pending",
  "total_price": 9.99,
  "order_date": "2025-02-25T12:00:00Z"
}



📍 Create a New Order
	•	Endpoint: POST /orders
	•	Description: Adds a new order.
	•	Request Body Example:

{
  "employee_id": 2,
  "krustomer_name": "Krustomer",
  "status": "pending",
  "total_price": 12.99
}


	•	Response Example:

{
  "id": 5,
  "employee_id": 2,
  "krustomer_name": "Krustomer",
  "status": "pending",
  "total_price": 12.99
}



📍 Update an Order
	•	Endpoint: PUT /orders/{id}
	•	Description: Updates an existing order (e.g., change status).
	•	Request Body Example:

{
  "status": "completed"
}


	•	Response Example:

{
  "id": 1,
  "employee_id": 2,
  "krustomer_name": "Krustomer",
  "status": "completed",
  "total_price": 9.99
}



Delete an Order
	•	Endpoint: DELETE /orders/{id}
	•	Description: Deletes an order.
	•	Response Example:

{ "message": "Order deleted successfully" }