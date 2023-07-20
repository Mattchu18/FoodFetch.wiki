# Database Schema and Backend Routes

## Database Schema
<img width="1190" alt="Screenshot 2023-06-13 at 9 09 55 AM" src="https://github.com/Mattchu18/FoodFetch/assets/113220412/c30d9b47-5c0c-40e0-8662-d7bf8cdf6b07">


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

## Orders (coming soon)
`GET /api/orders/user`
  * Returns the information for all current user orders

`GET /api/orders`
  * Returns the information for all orders

`GET /api/orders/:orderId`
  * Returns the information for one order

`POST /api/orders`
  * Creates a new order

`PUT /api/orders/:orderId`
  * Edits the information for one order

`DELETE /api/orders/:orderId`
  * Deletes an order


## Reviews
`GET /api/reviews/user`
  * Returns the information for all current user reviews

`GET /api/reviews`
  * Returns the information for all reviews

`GET /api/reviews/:reviewId`
  * Returns the information for one review

`POST /api/restaurants/:restaurantId/reviews`
  * Creates a new review

`PUT /api/reviews/:reviewId`
  * Edits the information for one review

`DELETE /api/reviews/:reviewId`
  * Deletes a review


## Restaurants 
`GET /api/restaurants`
  * Returns the information for all restaurants

`GET /api/restaurants/user`
  * Returns the information for all current user restaurants

`GET /api/restaurants/:restaurantId`
  * Returns the information for one restaurant

`POST /api/restaurants`
  * Creates a new restaurant

`PUT /api/restaurants/:restaurantId`
  * Edits the information for one restaurant

`DELETE /api/restaurants/:restaurantId`
  * Deletes a restaurant


## Dishes
`GET /api/dishes`
  * Returns the information for all dishes

`GET /api/restaurants/:restaurantId/dishes`
  * Returns the information for all dishes at a restaurant

`GET /api/restaurants/:restaurantId/dishes/:dishId`
  * Returns the information for one dish at a restaurant

`POST /api/restaurants/:restaurantId/dishes`
  * Creates a new dish for a restaurant

`PUT /api/restaurants/:restaurantId/dishes/:dishId`
  * Edits a dish for a restaurant

`DELETE /api/restaurants/:restaurantId/dishes/:dishesId`
  * Deletes a dish from a restaurant


## OrderDishes (coming soon)
`GET /api/order_dishes/:orderId`
  * Returns the all the dishes information for the order

`POST /api/order_dishes/:order_dish_id`
  * Creates a new OrderDish instance

`PUT /api/order_dishes/:order_dish_id`
  * Edits an OrderDish instance

`DELETE /api/order_dishes/:order_dish_id`
  * Deletes an OrderDish instance