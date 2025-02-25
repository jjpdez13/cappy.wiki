# 🦀 The Krusty Krab B.O.S.S. Backend API Documentation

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
# 🦀 The Krusty Krab B.O.S.S. Backend API Documentation

---

## **MENU ROUTES**

### **Get All Menu Categories**

Returns all menu categories available in the system.

* **Require Authentication:** true  
* **Request**
  * **Method:** `GET`
  * **Route path:** `/api/menu`
  * **Body:** none  

* **Successful Response**
  * **Status Code:** `200`
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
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
    ```

---

### **Get a Single Menu Category**

Returns details of a specific menu category.

* **Require Authentication:** true  
* **Request**
  * **Method:** `GET`
  * **Route path:** `/api/menu/{id}`
  * **Body:** none  

* **Successful Response**
  * **Status Code:** `200`
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "id": 1,
      "name": "Burgers",
      "description": "Tasty underwater burgers"
    }
    ```

* **Error Response: Menu Not Found**
  * **Status Code:** `404`
  * **Body:**
    ```json
    {
      "message": "Menu category not found"
    }
    ```

---

### **Create a New Menu Category**

Adds a new menu category to the system.

* **Require Authentication:** true  
* **Require Proper Authorization:** Admin role  
* **Request**
  * **Method:** `POST`
  * **Route path:** `/api/menu`
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "name": "Specials",
      "description": "Limited time items"
    }
    ```

* **Successful Response**
  * **Status Code:** `201`
  * **Body:**
    ```json
    {
      "id": 3,
      "name": "Specials",
      "description": "Limited time items"
    }
    ```

---

### **Update a Menu Category**

Updates details of an existing menu category.

* **Require Authentication:** true  
* **Require Proper Authorization:** Admin role  
* **Request**
  * **Method:** `PUT`
  * **Route path:** `/api/menu/{id}`
  * **Body:**
    ```json
    {
      "name": "Signature Burgers",
      "description": "Exclusive burger selection"
    }
    ```

* **Successful Response**
  * **Status Code:** `200`
  * **Body:**
    ```json
    {
      "id": 1,
      "name": "Signature Burgers",
      "description": "Exclusive burger selection"
    }
    
