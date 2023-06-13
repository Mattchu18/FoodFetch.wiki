# Database Schema and Backend Routes

## Database Schema
<img width="1207" alt="Screenshot 2023-06-12 at 8 35 55 PM" src="https://github.com/Mattchu18/FoodFetch/assets/113220412/fc6f4509-3eb3-405e-bcf5-e01b699eb084">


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

`PUT /api/orders/:orderId`
  * Edits the information for one order

`DELETE /api/orders/:orderId`
  * Deletes an order


## Reviews
`GET /api/user/reviews`
  * Returns the information for all current user reviews

`GET /api/reviews`
  * Returns the information for all reviews

`GET /api/reviews/:reviewId`
  * Returns the information for one review

`POST /api/reviews`
  * Creates a new review

`PUT /api/reviews/:reviewId`
  * Edits the information for one review

`DELETE /api/reviews/:reviewId`
  * Deletes a review


## Restaurants 
`GET /api/restaurants`
  * Returns the information for all restaurants

`GET /api/user/restaurants`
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

`DELETE /api/restaurants/:restaurantId/dishes/:dishesId`
  * Deletes a dish from a restaurant


## OrderDishes
`GET /api/order_dishes/:orderId`
  * Returns the all the dishes information for the order

`POST /api/order_dishes/:order_dish_id`
  * Creates a new OrderDish instance

`PUT /api/order_dishes/:order_dish_id`
  * Edits an OrderDish instance

`DELETE /api/order_dishes/:order_dish_id`
  * Deletes an OrderDish instance