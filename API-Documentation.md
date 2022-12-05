_API routes used to interact with the database._

## Contents
1. [User](https://github.com/kevinlongboy/Market/wiki/API-Documentation#user)
2. [Departments](https://github.com/kevinlongboy/Market/wiki/API-Documentation#departments)
3. [Products](https://github.com/kevinlongboy/Market/wiki/API-Documentation#products)
4. [Cart](https://github.com/kevinlongboy/Market/wiki/API-Documentation#cart)
3. [Orders](https://github.com/kevinlongboy/Market/wiki/API-Documentation#orders)
3. [Reviews](https://github.com/kevinlongboy/Market/wiki/API-Documentation#reviews)


<br>
<br>

---

## User

### All endpoints that require proper authorization

_All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s)._

> - Request: endpoints that require proper authorization
> - Error Response: Require proper authorization
>   - Status Code: 403
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Forbidden",
>       "statusCode": 403
>     }
>     ```

### Get the Current User

_Returns the information about the current user that is logged in._

> - Require Authentication: true
> - Request
>   - Method: GET
>   - URL: /api/session
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "firstName": "Smart",
>       "lastName": "Shopper",
>       "email": "demo@email.io"
>       "username": "ShopperShopper",
>       "url": "https://www.appacademy.io/",
>     }
>     ```

### Log In a User

_Logs in a current user with valid credentials and returns the current user's information._

> - Require Authentication: false
> - Request
>   - Method: POST
>   - URL: /api/session
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "email": "demo@email.io"
>       "password": "secret password"
>     }
>     ```
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "firstName": "Smart",
>       "lastName": "Shopper",
>       "email": "demo@email.io"
>       "token": ""
>     }
>     ```
> - Error Response: Invalid credentials
>   - Status Code: 401
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Invalid credentials",
>       "statusCode": 401
>     }
>     ```
> - Error response: Body validation errors
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation error",
>       "statusCode": 400,
>       "errors": {
>         "email": "Email is required",
>         "password": "Password is required"
>       }
>     }
>     ```

### Sign Up a User

_Creates a new user, logs them in as the current user, and returns the current
user's information._

> - Require Authentication: false
> - Request
>   - Method: POST
>   - URL: /api/users
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "firstName": "Smart",
>       "lastName": "Shopper",
>       "email": "demo@email.io"
>       "password": "secret password"
>     }
>     ```
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "firstName": "Smart",
>       "lastName": "Shopper",
>       "email": "demo@email.io"
>       "token": ""
>     }
>     ```
> - Error response: User already exists with the specified email
>   - Status Code: 403
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "User already exists",
>       "statusCode": 403,
>       "errors": {
>         "email": "User with that email already exists"
>       }
>     }
>     ```
> - Error response: Body validation errors
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation error",
>       "statusCode": 400,
>       "errors": {
>         "email": "Invalid email",
>         "firstName": "First Name is required",
>         "lastName": "Last Name is required"
>       }
>     }
>     ```

<br>
<br>

---

## Departments

### Get All Departments
_Return a list of all the departments_

> - Require Authentication: true
> - Request
>   - Method: GET
>   - URL: /api/session
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>       "Departments": [
>           {
>               "id": 1,
>               "name": "Department name",
>               "url": "https://kl-market.herokuapp.com/",
>           }
>       ]
>     ```



### Get All Products in a Department




<br>
<br>

---

## Products

<br>
<br>

---

## Cart

<br>
<br>

---

## Orders

<br>
<br>

---


## Reviews

<br>
<br>