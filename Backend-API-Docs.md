# 🦀 The Krusty Krab B.O.S.S. 
## Backend API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: `401`
  * Headers:
    * `Content-Type: application/json`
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
  * Status Code: `403`
  * Headers:
    * `Content-Type: application/json`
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

* Require Authentication: `true`
* Request
  * Method: GET
  * Route path: `/api/session/current`
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: `200`
  * Headers:
    * `Content-Type: application/json`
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
  * Status Code: `200`
  * Headers:
    * `Content-Type: application/json`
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
  * Status Code: `200`
  * Headers:
    * `Content-Type: application/json`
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
  * Status Code: `401`
  * Headers:
    * `Content-Type: application/json`
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error Response: Body validation errors
  * Status Code: `400`
  * Headers:
    * `Content-Type: application/json`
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

* Require Authentication: `false`
* Request
  * Method: POST
  * Route path: `/api/session/signup`
  * Headers:
    * `Content-Type: application/json`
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
  * Status Code: `201`
  * Headers:
    * `Content-Type: application/json`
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
  * Status Code: `500`
  * Headers:
    * `Content-Type: application/json`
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
  * Status Code: `400`
  * Headers:
    * `Content-Type: application/json`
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

## MENU ROUTES

### Get All Menu Categories

Returns all menu categories available in the system.

* Require Authentication: true  
* Request
  * Method: `GET`
  * Route path: `/api/menu`
  * Body: none  

* Successful Response
  * Status Code: `200`
  * Headers:
    * `Content-Type: application/json`
  * Body:
    ```json
    [
      {
        "id": 1,
        "name": "Patties",
        "description": "Tasty underwater patties"
      },
      {
        "id": 2,
        "name": "Drinks",
        "description": "Refreshing beverages"
      }
    ]
    ```

---

### Get a Single Menu Category

Returns details of a specific menu category.

* Require Authentication: true  
* Request
  * Method: `GET`
  * Route path: `/api/menu/{id}`
  * Body: none  

* Successful Response
  * Status Code: `200`
  * Headers:
    * `Content-Type: application/json`
  * Body:
    ```json
    {
      "id": 1,
      "name": "Patties",
      "description": "Tasty underwater patties"
    }
    ```

* Error Response: Menu Not Found
  * Status Code: `404`
  * Body:
    ```json
    {
      "message": "Menu category not found"
    }
    ```

---
### Create a New Menu Category

Adds a new menu category to the system.

* Require Authentication: true
* Require Proper Authorization: Admin role
* Request
  * Method: `POST`
  * Route path: `/api/menu`
  * Headers: 
    * `Content-Type: application/json`
  * Body:
    ```json
    {
      "name": "Specials",
      "description": "Limited time items"
    }
    ```

* Successful Response
  * Status Code: `201`
  * Body:
    ```json
    {
      "id": 1,
      "name": "Specials",
      "description": "Limited time items"
    }
    ```
___

### Update a Menu Category

Updates details of an existing menu category
* Require Authentication: true  
* Require Proper Authorization: Admin role  
* Request
  * Method: PUT
  * Route path: `/api/menu/{id}`
  * Body: 
    ```json
    {
      "name": "Signature Patties",
      "description": "Exclusive patty selection"
    }
    ```

* Successful Response
  * Status Code: 200
  * Body: 
    ```json
    {
      "id": 1,
      "name": "Signature Patties",
      "description": "Exclusive patty selection"
    } 
    ```
___

### Delete a Menu Category

Removes a category from the database.

* Require Authentication: true
* Require Proper Authorization: Admin role
* Request
  * Method: DELETE
  * Route path: `/api/menu/{id}`

* Successful Response
  * Status Code: 200
  * Body: 
  ```json
  {
    "message": "Menu category deleted successfully"
  } 
  ```
___

## MENU ITEMS ROUTES

### Get All Menu Items

Returns a list of all individual menu items.
* Require Authentication: true
* Request 
  * Method: GET
  * Route path: `/api/menu-items`

* Successful Response: 
  ```json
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
  ```
___

### Get Single Menu Item

Returns details of a single menu item.

* Require Authentication: true
* Require Proper Authorization: Admin role
* Request 
  * Method: GET
  * Route path: `/api/menu-items/{id}`

* Successful Response:
    ```json
    {
      "id": 1,
      "menu_id": 1,
      "name": "Krabby Patty",
      "quantity": 1,
      "is_active": true
    }
    ```
___

### Create a New Menu Item

Adds a new menu item to the menu.

* Requires Authentication: true
* Requires Proper Authorization: Admin role
* Request
  * Method: POST
  * Route path: `/api/menu-items`
  * Body: 
    ```json
    {
     "menu_id": 1,
     "name": "Deluxe Krabby Patty",
     "quantity": 1,
     "is_active": true
    }
    ```

* Successful Response: 
    ```json
    {
     "id": 5,
     "menu_id": 1,
     "name": "Deluxe Krabby Patty",
     "quantity": 1,
     "is_active": true
    }
    ```
___

### Update a Menu Item

Updates a menu item to reflect changes.

* Requires Authentication: true
* Requires Proper Authorization: Admin role
* Request
  * Method: PUT
  * Route path: `/api/menu-items/{id}`
  * Body: 
    ```json
    {
     "name": "SUPER Deluxe Krabby Patty",
     "quantity": 1,
     "is_active": false
    }
    ```

* Successful Response: 
    ```json
    {
     "id": 5,
     "menu_id": 1,
     "name": "SUPER Deluxe Krabby Patty",
     "quantity": 1,
     "is_active": false
    }
    ```
___

### Delete a Menu Item

Removes a menu item from the menu (not just out of stock but never to be served again).

* Require Authentication: true
* Require Proper Authorization: Admin role
* Request
  * Method: DELETE
  * Route path: `/api/menu-items/{id}`

* Successful Response:
    ```json
    { 
     "message": "Menu item deleted successfully"
    }
    ```
___

## ORDERS ROUTES

### Get All Orders

Retrieves all customer orders.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: `/api/orders`

* Successful Response
    ```json 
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
    ```
---

### Get Single Order 

Retrieves a single order.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: `/api/orders/{id}`

* Successful Response
   ```json
   {
    "id": 1,
    "employee_id": 2,
    "krustomer_name": "Krustomer",
    "status": "pending",
    "total_price": 9.99,
    "order_date": "2025-02-25T12:00:00Z"
   }
   ```
___

### Create a New Order

Adds an order to the orders list. (by time created at, oldest on top)

* Require Authentication: true
* Request 
  * Method: POST
  * Route path: `/api/orders`
  * Body: 
    ```json
    {
     "employee_id": 2,
     "krustomer_name": "Krustomer",
     "status": "pending",
     "total_price": 12.99
    }
    ```

* Successful Response:
    ```json
    {
     "id": 5,
     "employee_id": 2,
     "krustomer_name": "Krustomer",
     "status": "pending",
     "total_price": 12.99
    }
    ```
___

### Update an Order

Updates an existing order.

* Require Authentication: true
* Request 
  * Method: PUT
  * Route path: `/api/orders/{id}`
  * Body: 
    ```json
    {
     "status": "completed",
    }
    ```

* Successful Response:
    ```json
    {
     "id": 5,
     "employee_id": 2,
     "krustomer_name": "Krustomer",
     "status": "completed",
     "total_price": 12.99
    }
    ```
___

### Delete an Order

Deletes an order from the system.

* Require Authentication: true  
* Require Proper Authorization: Admin role  
* Request
  * Method: `DELETE`
  * Route path: `/api/orders/{id}`

* Successful Response
  ```json
  {
    "message": "Order deleted successfully"
  }
  ```

---

## ORDER ITEMS ROUTES

### Get All Order Items

Returns all items associated with orders.

* Require Authentication: true  
* Request
  * Method: `GET`
  * Route path: `/api/order-items`

* Successful Response
  ```json
  [
    {
      "id": 1,
      "order_id": 5,
      "menu_id": 2,
      "quantity": 1,
      "price": 5.99
    }
  ]
  ```

---

### Get a Single Order Item

Returns details of a specific order item.

* Require Authentication: true  
* Request
  * Method: `GET`
  * Route path: `/api/order-items/{id}`

* Successful Response
  ```json
  {
    "id": 1,
    "order_id": 5,
    "menu_id": 2,
    "quantity": 1,
    "price": 5.99
  }
  ```

---

### Create a New Order Item

Adds an item to an existing order.

* Require Authentication: true  
* Request
  * Method: `POST`
  * Route path: `/api/order-items`
  * Body:
    ```json
    {
      "order_id": 5,
      "menu_id": 2,
      "quantity": 1,
      "price": 5.99
    }
    ```

* Successful Response
  ```json
  {
    "id": 3,
    "order_id": 5,
    "menu_id": 2,
    "quantity": 1,
    "price": 5.99
  }
  ```

---

### Update an Order Item

Updates an existing item in an order.

* Require Authentication: true  
* Request
  * Method: `PUT`
  * Route path: `/api/order-items/{id}`
  * Body:
    ```json
    {
      "quantity": 2
    }
    ```

* Successful Response
  ```json
  {
    "id": 1,
    "order_id": 5,
    "menu_id": 2,
    "quantity": 2,
    "price": 5.99
  }
  ```

---

### Delete an Order Item

Removes an item from an order.

* Require Authentication: true  
* Require Proper Authorization: Admin or Manager role  
* Request
  * Method: `DELETE`
  * Route path: `/api/order-items/{id}`

* Successful Response
  ```json
  {
    "message": "Order item deleted successfully"
  }
  ```
