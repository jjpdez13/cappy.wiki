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

## PAYMENT ROUTES

### Get All Payments

Returns all payments for the logged-in user, (only Mr. Krabs should be authorized for this page).

* **Require Authentication**: true
* **Require Authorization**: true
* **Request**  
  - **Method**: GET  
  - **Route path**: `/api/users/1/expenses` 
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "Owes Expenses": [
          {
            "amount": 10000.0,
            "createdBy": 1,
            "description": "meats",
            "id": 1,
            "company": "Neptune's Cuts",
            "settled": false,
            "userId": 3
        },
        {
            "amount": 45.0,
            "createdBy": 1,
            "description": "AYCE dinner with friends",
            "id": 1,
            "participants": [
                "marnie",
                "bobbie"
            ],
            "settled": false,
            "userId": 3
        }
      ]
    }
    ```

### Create a Payment to a vendor

Creates a new payment using `company`.

- **Require Authentication**: true  
- **Require Proper Authorization**: Only Mr. Krabs can create payments.  
- **Request**  
  - **Method**: `POST`  
  - **Route path**: `/api/expenses`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  

    ```json
    {
      "description": "Lunch at café",
      "amount": 25.00,
      "participants": ["username1", "username2"]
    }
    ```

---

#### Successful Response

- **Status Code**: `201`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

  ```json
  {
    "id": 2,
    "description": "Lunch at café",
    "amount": 25.00,
    "settled": false,
    "createdBy": "john_doe",
    "participants": [
      {
        "username": "username1",
        "settled": false
      },
      {
        "username": "username2",
        "settled": false
      }
    ]
  }
Error Response: Participant Not Found
Status Code: 404

Headers:

Content-Type: application/json
Body:

```json

{
  "message": "Participant not found"
}
```
Error Response: Validation Errors
Status Code: 400

Headers:

Content-Type: application/json
Body:

```json

{
  "message": "Validation error",
  "errors": {
    "description": "Description is required",
    "amount": "Amount must be a positive number",
    "participants": "At least one participant is required"
  }
}
```

### Delete an Expense

Deletes a specific expense created by the current user.

* **Require Authentication**: true  
* **Require Proper Authorization**: Only the user who created the expense can delete it.  
* **Request**  
  - **Method**: DELETE  
  - **Route Path**: `/api/expenses/:id`  
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "message": "Expense deleted successfully"
    }
    ```

#### Error Responses

1. **Expense Not Found**  
   - **Status Code**: `404`  
   - **Body**:  

    ```json
    {
      "message": "Expense couldn't be found"
    }
    ```

---

### Settle an Expense

Marks a specific expense as settled by all participants.

* **Require Authentication**: true  
* **Require Proper Authorization**: Only the creator of the expense or a participant can settle it.  
* **Request**  
  - **Method**: PUT  
  - **Route Path**: `/api/expenses/:id/settle`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  

    ```json
    {
      "settled": true
    }
    ```

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "id": 1,
      "description": "Dinner with friends",
      "amount": 50.00,
      "settled": true,
      "createdBy": 1,
      "createdAt": "2025-01-18T12:30:00"
      "participants": [
        {
          "username": "username1",
          "settled": true
        },
        {
          "username": "username2",
          "settled": true
        }
      ],
      "updatedAt": "2025-01-23T15:30:00"
    }
    ```

#### Error Responses

1. **Expense Not Found**  
   - **Status Code**: `404`  
   - **Body**:  

    ```json
    {
      "message": "Expense couldn't be found"
    }
    ```

2. **Expense Already Settled**  
   - **Status Code**: `400`  
   - **Body**:  

    ```json
    {
      "message": "Expense is already settled"
    }
    ```
---

## COMMENT ROUTES

### Get All Comments for an Expense

Returns all comments for a specific expense.

* Require Authentication: true
* Require Proper Authorization: true
* Request
  * Method: GET
  * Route path: `/api/expenses/:id/comments`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
    "comments": [
        {
            "comment_text": "*showers with praise*",
            "created_at": "2025-01-29T17:39:06.723039",
            "expense_id": 7,
            "id": 10,
            "updated_at": "2025-01-29T17:39:06.723060",
            "user_id": 1
        },
        {
            "comment_text": "That's what she said.",
            "created_at": "2025-01-29T17:39:06.723039",
            "expense_id": 7,
            "id": 14,
            "updated_at": "2025-01-29T17:39:06.723060",
            "user_id": 2
        }
    ],
    "current_page": 1,
    "pages": 1,
    "total": 2
}
```

* Error Response: Expense not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "error": "Expense not found"
    }
    ```

### Add a Comment to an Expense

Allows a user to add a comment to an expense.

* Require Authentication: true
* Require Proper Authorization: Only participants of the expense can comment.
* Request
  * Method: POST
  * Route path: `/api/expenses/:id/comments`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comment_text": "This is AWESOME!"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
{
    "comment": {
        "comment_text": "This is AWESOME!",
        "created_at": "2025-01-31T17:07:09.367363",
        "expense_id": 3,
        "id": 15,
        "updated_at": "2025-01-31T17:07:09.367376",
        "user_id": 3
    }
}
    ```

* Error Response: Validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "error": "Content cannot be empty"
    }
    ```

---

## PAYMENT ROUTES

### Get All Payments for an Expense

Returns all payments associated with a specific expense.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: GET
  * Route path: `/api/expenses/:id/payments`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Payments": [
        {
          "id": 1,
          "expense": {
                        "expenseId": 1,
                        "description": "Dinner with friends", 
                        "amount": 25.00, 
                        "settled": false,
                        "created_by": 1, 
                        "created_at": 2025-01-23T13:00:00, 
                      },
          "user": {
                       "userId": 1,
                       "firstName": "Billy",
                       "lastName": "Bob",
                       "email": "booleen@booleen.net",
                       "username": "booleenpapi101"
                    }
          "amount": 25.00,
          "paidAt": "2025-01-23T15:00:00"
        }
      ]
    }
    ```

* Error Response: Expense not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Expense couldn't be found"
    }
    ```


### Add a Payment to an Expense

Allows a user to record a payment made toward an expense.

* Require Authentication: true
* Require Proper Authorization: Only participants of the expense can record payments.
* Request
  * Method: POST
  * Route path: `/api/expenses/:id/payments`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "username": "username10"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 5,
        "expense": {
                        "expenseId": 1,
                        "description": "Gassing up the homies", 
                        "amount": 30.00, 
                        "settled": false,
                        "created_by": 1, 
                        "created_at": 2025-01-23T13:00:00, 
                      },
          "user": {
                       "userId": 1,
                       "firstName": "Joe",
                       "lastName": "John",
                       "email": "booleen@booleen.net",
                       "username": "booleenpapi101"
                    }
      "amount": 30.00,
      "paidAt": "2025-01-23T15:30:00"
    }
    ```

* Error Response: Validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "amount": "Payment amount must be the split amount"
      }
    }
    ```

* Error Response: Expense not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Expense couldn't be found"
    }
    ```
  
---

## Get All Payments of the Current User

Returns all payments made by the logged-in user, providing a detailed payment history.

- **Require Authentication**: true  
- **Require Authorization**: true  
- **Request**  
  - **Method**: `GET`  
  - **Route path**: `/api/payments`  
  - **Body**: None  

---

### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

  ```json
  {
    "Payments": [
      {
        "id": 1,
           "expense": {
                        "expenseId": 1,
                        "description": "Making questionable decisions", 
                        "amount": 100.00, 
                        "settled": false,
                        "created_by": 1, 
                        "created_at": 2025-01-23T13:00:00, 
                      },
           "user": {
                       "userId": 1,
                       "firstName": "Ben",
                       "lastName": "Ji",
                       "email": "benji@hotmail.net",
                       "username": "benjiiscool"
                    }
        "amount": 100.00,
        "paidAt": "2025-01-23T14:00:00",
        "participants": [username1, username2]
      }
    ]
  }

Error Response: Payments Not Found
Status Code: 404

Headers:

Content-Type: application/json
Body:

```json

{
  "message": "No payments found for the current user"
}
```

---

## FRIENDS ROUTES

### Get All Friends

Returns a list of all friends for the logged-in user.

* **Require Authentication**: true  
* **Request**  
  - **Method**: GET  
  - **Route Path**: `/api/users/current/friends`
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "Friends": {
        userId: {
                "id": 1,
                "firstName": "Alice",
                "lastName": "Johnson",
                "email": "alice.johnson@example.com",
                "username": "alicej"
               },
        friendId: [ 
               {
                "id": 2,
                "firstName": "Bob",
                "lastName": "Smith",
                "email": "bob.smith@example.com",
                "username": "bobsmith"
                "createdAt": "2025-01-02T14:00:00"
               },
               {
                "id": 5,
                "firstName": "Dan",
                "lastName": "Speed",
                "email": "dan.speeeeeee@aol.org",
                "username": "dandaman8008"
                "createdAt": "2025-01-04T14:00:00"
               }
      ]
    }
    ```

---

### Add a Friend

Sends a friend request to add a friend.

* **Require Authentication**: true
* **Require Authorization**: true  
* **Request**  
  - **Method**: POST  
  - **Route Path**: `/api/friends`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  

    ```json
    {
      "username": "ayase<3"
    }
    ```

#### Successful Response

- **Status Code**: `201`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "message": "Friend request sent successfully"
    }
    ```

#### Error Responses

1. **Friend Already Added**  
   - **Status Code**: `400`  
   - **Body**:  

    ```json
    {
      "message": "User is already your friend"
    }
    ```

2. **User Not Found**  
   - **Status Code**: `404`  
   - **Body**:  

    ```json
    {
      "message": "User not found"
    }
    ```

---

### Accept a Friend Request

Accepts a pending friend request.

* **Require Authentication**: true  
* **Require Authorization**: true  
* **Request**  
  - **Method**: PUT  
  - **Route Path**: `/api/friends`
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "message": "Friend request accepted"
    }
    ```

#### Error Responses

1. **Friend Request Not Found**  
   - **Status Code**: `404`  
   - **Body**:  

    ```json
    {
      "message": "Friend request not found"
    }
    ```

---

### Remove a Friend

Removes a friend from the logged-in user's friend list.

* **Require Authentication**: true
* **Require Authorization**: true
* **Request**  
  - **Method**: DELETE  
  - **Route Path**: `/api/friends/:id`  
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "message": "Friend removed"
    }
    ```

#### Error Responses

1. **Friend Not Found**  
   - **Status Code**: `404`  
   - **Body**:  

    ```json
    {
      "message": "Friend not found"
    }
    ```

---

### Get All Pending Friend Requests

Returns a list of all pending friend requests for the logged-in user.

* **Require Authentication**: true
* **Require Authorization**: true
* **Request**  
  - **Method**: GET  
  - **Route Path**: `/api/users/current/friends/requests`  
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "PendingRequests": [
        userId: {
          "id": 1,
          "firstName": "Charlie",
          "lastName": "Brown",
          "email": "charlie.brown@example.com",
          "username": "charlieb"
        },
        userId: {
          "id": 2,
          "firstName": "Dana",
          "lastName": "White",
          "email": "dana.white@example.com",
          "username": "danawhite"
        }
      ]
    }
    ```
