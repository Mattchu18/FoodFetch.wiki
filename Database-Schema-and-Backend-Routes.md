# Database Schema and Backend Routes

## Database Schema
<img width="1133" alt="Screenshot 2023-06-12 at 5 13 29 PM" src="https://github.com/Mattchu18/FoodFetch/assets/113220412/1bc09943-e95f-4ea0-9b96-2910242bf67f">


## Backend Routes

## Users

`GET /api/users/`
  * Returns the information

`GET /api/users/:userId`
  * Returns the information for one User

## Sessions

`GET /api/auth` 
  * Returns the information for the logged in user

`POST /api/auth/signup`
  * Signs a new user up

`POST /api/auth/login`
  * Logs in a user

`DELETE /api/auth/`
  * Logs out a user

## Orders
`GET /api/user/orders`
  * Returns the information for all current user orders

`GET /api/orders`
  * Returns the information for all orders

`GET /api/orders/:orderId`
  * Returns the information for one order

`PUT /api/orders/:orderId`
  * Edits the information for one order

`POST /api/orders`
  * Creates a new order

`DELETE /api/orders/:orderId`
  * Deletes an order

## Reviews
`GET /api/user/reviews`
  * Returns the information for all current user reviews

`GET /api/reviews`
  * Returns the information for all reviews

`GET /api/reviews/:reviewId`
  * Returns the information for one review

`POST /api/review`
  * Creates a new review

`DELETE /api/review/:reviewId`
  * Deletes a review
