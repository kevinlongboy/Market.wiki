_API routes used to interact with the database._

## Contents
1. [User](https://github.com/kevinlongboy/Market/wiki/API-Documentation#user)
2. [Departments](https://github.com/kevinlongboy/Market/wiki/API-Documentation#departments)
3. [Products](https://github.com/kevinlongboy/Market/wiki/API-Documentation#products)
4. [Cart](https://github.com/kevinlongboy/Market/wiki/API-Documentation#cart)
5. [Orders](https://github.com/kevinlongboy/Market/wiki/API-Documentation#orders)
6. [Reviews](https://github.com/kevinlongboy/Market/wiki/API-Documentation#reviews)
7. [Favorites](https://github.com/kevinlongboy/Market/wiki/API-Documentation#favorites)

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
>       "username": "SmartShopper",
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

### Get all Departments
_Returns all the Departments._

> - Require Authentication: false
> - Request
>   - Method: GET
>   - URL: /api/departments
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "Departments": [
>         {
>           "id": 1,
>           "name": "Personal Care",
>           "url": "https://kl-market.herokuapp.com/",
>         }
>       ]
>     }
>     ```

<br>

### Get all Products by a Department's id
_Returns all the products that belong to a department specified by id._

> - Require Authentication: false
> - Request
>   - Method: GET
>   - URL: /api/department/:departmentId/products
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "Reviews": [
>         {
>           "id": 1,
>           "name": "Personal Care",
>           "url": "https://kl-market.herokuapp.com/",
>           "Products": [
>             {
>               "id": 1,
>               "name": "Colgate Max Fresh Toothpaste...",
>               "brand": "Colgate",
>               "price": 2.89,
>               "description": "You can breathe confidently...",
>               "numReviews": 1,
>               "avgRating": 5,
>               "previewImage": "https://kl-market.herokuapp.com/",
>             }
>           ]
>         }
>       ]
>     }
>     ```

<br>
<br>

---

## Products

### Get details of a Product from an id
_Returns the details of a spot specified by its id._

> - Require Authentication: false
> - Request
>   - Method: GET
>   - URL: /api/products/:productId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "name": "Colgate Max Fresh Toothpaste...",
>       "brand": "Colgate",
>       "price": 2.89,
>       "description": "You can breathe confidently...",
>       "numReviews": 1,
>       "avgRating": 5,
>       "ProductImages": [
>         {
>           "id": 1,
>           "url": "https://kl-market.herokuapp.com/",
>         },
>       ],
>       "Department": {
>         "id": 1,
>         "name": "Personal Care",
>         "url": "https://kl-market.herokuapp.com/",
>       }
>     }
>     ```
> - Error response: Couldn't find a Product with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Product couldn't be found",
>       "statusCode": 404
>     }
>     ```

<br>

### Get all Reviews by a Products's id
_Returns all the reviews that belong to a product specified by id._

> - Require Authentication: false
> - Request
>   - Method: GET
>   - URL: /api/spots/:spotId/reviews
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "Reviews": [
>         {
>           "id": 1,
>           "productId": 1,
>           "userId": 1,
>           "title": "Sample title",
>           "description": "Sample description",
>           "rating": 5,
>           "createdAt": "2021-11-19 20:39:36",
>           "updatedAt": "2021-11-19 20:39:36",
>           "User": {
>             "id": 1,
>             "firstName": "Smart",
>             "lastName": "Shopper"
>           },
>         }
>       ]
>     }
>     ```
> - Error response: Couldn't find a Product with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Product couldn't be found",
>       "statusCode": 404
>     }
>     ```

<br>

### Create a Review for a Product based on the Product's id
_Create and return a new review for a product specified by id._

> - Require Authentication: true
> - Request
>   - Method: POST
>   - URL: /api/products/:productId/reviews
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "title": "Sample title"
>       "description": "Sample description",
>       "rating": 5
>     }
>     ```
> - Successful Response
>   - Status Code: 201
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "userId": 1,
>       "productId": 1,
>       "title": "Sample title"
>       "description": "Sample description",
>       "rating": 5
>       "createdAt": "2021-11-19 20:39:36",
>       "updatedAt": "2021-11-19 20:39:36"
>     }
>     ```
> - Error Response: Body validation errors
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation error",
>       "statusCode": 400,
>       "errors": {
>         "title": "Review title is required",
>         "description": "Review description is required",
>         "rating": "Rating must be an integer from 1 to 5"
>       }
>     }
>     ```
> - Error response: Couldn't find a Product with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Product couldn't be found",
>       "statusCode": 404
>     }
>     ```
> - Error response: Review from the current user already exists for the Product
>   - Status Code: 403
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "User already has a review for this product",
>       "statusCode": 403
>     }
>     ```

<br>
<br>

---

## Cart

### Get all Products in the Current User's Cart
_Return all the products in the current user's cart._

> - Require Authentication: true
> - Request
>   - Method: GET
>   - URL: /api/cart
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "userId": 1,
>       "subtotal": 5.00
>       "Products": [
>         {
>           "cartId": 1,
>           "departmentId": 1,
>           "productId": 1,
>           "name": "Colgate Max Fresh Toothpaste...",
>           "brand": "Colgate",
>           "price": 2.89,
>           "description": "You can breathe confidently...",
>           "previewImage": "https://kl-market.herokuapp.com/",
>         }
>       ]
>     }
>     ```

<br>

### Add an Item to the Current User's Cart
_Add an item to the current user's cart_

> - Require Authentication: true
> - Request
>   - Method: POST
>   - URL: /api/cart/
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "productId": 1
>     }
>     ```
> - Successful Response
>   - Status Code: 201
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "departmentId": 1,
>       "name": "Colgate Max Fresh Toothpaste...",
>       "brand": "Colgate",
>       "price": 2.89,
>       "description": "You can breathe confidently...",
>       "previewImage": "https://kl-market.herokuapp.com/",
>     }
>     ```
> - Error Response: Body validation errors
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation error",
>       "statusCode": 400,
>       "errors": {
>         "productId": "Product ID required",
>       }
>     }
>     ```
> - Error response: Couldn't find a Product with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Product couldn't be found",
>       "statusCode": 404
>     }
>     ```

<br>

### Remove an Item from the Current User's Cart
_Remove an item from the current user's cart_

> - Require Authentication: true
> - Require proper authorization: Product must belong to the current user
> - Request
>   - Method: DELETE
>   - URL: /api/cart/:cartId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Successfully deleted",
>       "statusCode": 200
>     }
>     ```
> - Error response: Couldn't find a Product with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Cart item couldn't be found",
>       "statusCode": 404
>     }

<br>
<br>

---

## Orders

### Get all Orders owned by the Current User
_Returns all the orders owned (created) by the current user._

> - Require Authentication: true
> - Request
>   - Method: GET
>   - URL: /api/orders/
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "Orders": [
>         {
>           "id": 1,
>           "userId": 1,
>           "status": "Fulfilled",
>           "total": 5.00,
>           "createdAt": "2021-11-19 20:39:36",
>           "Products": [
>             {
>               "id": 1,
>               "departmentId": 1,
>               "name": "Colgate Max Fresh Toothpaste...",
>               "brand": "Colgate",
>               "price": 2.89,
>               "description": "You can breathe confidently...",
>               "previewImage": "https://kl-market.herokuapp.com/",
>             }
>           ],
>         }
>       ]
>     }
>     ```

<br>

### Create an Order
_Creates and returns a new order._

> - Require Authentication: true
> - Request
>   - Method: POST
>   - URL: /api/orders
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     "total": 5,
>     "Products" : [
>       {
>         "id": 1,
>       }
>     ]
>     ```
> - Successful Response
>   - Status Code: 201
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "userId": 1,
>       "status": "Fulfilled",
>       "total": 5.00,
>       "createdAt": "2021-11-19 20:39:36",
>           "Products": [
>             {
>               "id": 1,
>               "departmentId": 1,
>               "name": "Colgate Max Fresh Toothpaste...",
>               "brand": "Colgate",
>               "price": 2.89,
>               "description": "You can breathe confidently...",
>               "previewImage": "https://kl-market.herokuapp.com/",
>             }
>           ],
>       }
>     ```
> - Error Response: Body validation error
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation Error",
>       "statusCode": 400,
>       "errors": {
>         "total": "Total is required",
>         "Products": "Products is required",
>       }
>     }
>     ```

<br>
<br>

---


## Reviews

### Get all Reviews of the Current User
_Returns all the reviews written by the current user._

> - Require Authentication: true
> - Request
>   - Method: GET
>   - URL: /api/reviews/current
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "Reviews": [
>         {
>           "id": 1,
>           "productId": 1,
>           "userId": 1,
>           "title": "Sample title",
>           "description": "Sample description",
>           "rating": 5,
>           "createdAt": "2021-11-19 20:39:36",
>           "updatedAt": "2021-11-19 20:39:36",
>           },
>           "Product": {
>               "id": 1,
>               "departmentId": 1,
>               "name": "Colgate Max Fresh Toothpaste...",
>               "brand": "Colgate",
>               "price": 2.89,
>               "description": "You can breathe confidently...",
>               "previewImage": "https://kl-market.herokuapp.com/",
>           },
>         }
>       ]
>     }
>     ```

<br>

### Edit a Review
Update and return an existing review.

> - Require Authentication: true
> - Require proper authorization: Review must belong to the current user
> - Request
>   - Method: PUT
>   - URL: /api/reviews/:reviewId
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "title": "Sample title",
>       "description": "Sample description",
>       "rating": 5,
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
>       "productId": 1,
>       "userId": 1,
>       "title": "Sample title",
>       "description": "Sample description",
>       "rating": 5,
>       "createdAt": "2021-11-19 20:39:36",
>       "updatedAt": "2021-11-19 20:39:36",
>     }
>     ```
> - Error Response: Body validation errors
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation error",
>       "statusCode": 400,
>       "errors": {
>         "title": "Title is required",
>         "description": "Description is required",
>         "rating": "Rating is required",
>       }
>     }
>     ```

<br>

### Delete a Review
_Delete an existing review._

> - Require Authentication: true
> - Require proper authorization: Review must belong to the current user
> - Request
>   - Method: DELETE
>   - URL: /api/reviews/:reviewId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Successfully deleted",
>       "statusCode": 200
>     }
>     ```
> - Error response: Couldn't find a Review with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Review couldn't be found",
>       "statusCode": 404
>     }
>     ```

<br>
<br>

---

## Favorites

### Get all Favorites Products of the Current User
_Return all the favorite products of the current user._

> - Require Authentication: true
> - Request
>   - Method: GET
>   - URL: /api/favorites
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "userId": 1,
>       "Products": [
>         {
>           "favoriteId": 1,
>           "departmentId": 1,
>           "productId": 1,
>           "name": "Colgate Max Fresh Toothpaste...",
>           "brand": "Colgate",
>           "price": 2.89,
>           "description": "You can breathe confidently...",
>           "previewImage": "https://kl-market.herokuapp.com/",
>         }
>       ]
>     }
>     ```

<br>

### Add an Item to the Current User's Favorites
_Add an item to the current user's favorites_

> - Require Authentication: true
> - Request
>   - Method: POST
>   - URL: /api/favorites
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "productId": 1
>     }
>     ```
> - Successful Response
>   - Status Code: 201
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "departmentId": 1,
>       "name": "Colgate Max Fresh Toothpaste...",
>       "brand": "Colgate",
>       "price": 2.89,
>       "description": "You can breathe confidently...",
>       "previewImage": "https://kl-market.herokuapp.com/",
>     }
>     ```
> - Error Response: Body validation errors
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation error",
>       "statusCode": 400,
>       "errors": {
>         "productId": "Product ID required",
>       }
>     }
>     ```
> - Error response: Couldn't find a Product with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Product couldn't be found",
>       "statusCode": 404
>     }
>     ```
> - Error response: Product is already a favorite
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Product is already a favorite",
>       "statusCode": 400
>     }
>     ```

<br>

### Remove an Item from the Current User's Favorites
_Remove an item from the current user's favorites_

> - Require Authentication: true
> - Require proper authorization: Product must belong to the current user
> - Request
>   - Method: DELETE
>   - URL: /api/favorites/:favoriteId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Successfully deleted",
>       "statusCode": 200
>     }
>     ```
> - Error response: Couldn't find a Product with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Favorite item couldn't be found",
>       "statusCode": 404
>     }