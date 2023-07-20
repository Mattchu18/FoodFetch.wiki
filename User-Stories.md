# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, phone number, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality

  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality.

  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.


## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

  * When I'm on either the /signup or /login pages:

    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a home page that tells me to enter my address to look for nearby restaurants.
      * So that I can easily log out to keep my information secure.

# Reviews

## Create a Review
* As a logged in user, I want to create a review for a restaurant I ordered from.
  * When I am on the "Orders" page:
    * I can create a review for the restaurant I ordered from
      * Post a review button will appear next to the order

## Read a Review
* As a logged in user, I want to be able to read my reviews.
  * When I am on the "Order" page:
    * I will be able to see my review I made on the specific order I made

## Update a Review
* As a logged in user, I want to be able to update my reviews.
  * When I am on the "Order" page:
    * I will be able to edit my review text and rating I made on a specific order

## Delete a Review 
* As a logged in user, I want to be able to delete my reviews.
  * When I am on the "Order" page: 
    * I will be able to delete my review and a modal will appear so I can confirm my delete or cancel 


# Restaurants 

## Create a Restaurant
* As a logged in user, who is a restaurant owner, I want to be able to create a restaurant
  * When I am on the "Home" page a "Manage Restaurants" button will appear:
    * I can click "create restaurant" to be redirected to a Restaurant form
      * I will be able to give my restaurant a name, address, phone number, cuisine type, opening and closing times.

## Read a Restaurant
* As a logged in user, who is a restaurant owner, I want to be able to view my restaurants
  * When I am on the "Manage Restaurants" page:
    * I can see all my restaurants I own

## Update a Restaurant
* As a logged in user, who is a restaurant owner, I want to be able to update my restaurants
  * When I am on the "Manage Restaurants" page:
    * I can click the "Edit" button to edit my name, phone_number, and hours of operation.

## Delete a Restaurant
* As a logged in user, who is a restaurant owner, I want to be able to update my restaurants
  * When I am on the "Manage Restaurants" page:
    * I can click the "delete" button to delete my restaurant

# Dishes

## Create a dish
  * As a logged in user, who is a restaurant owner, I want to be able to create a dish for my restaurant
    * When I am viewing my restaurant page:
      * I will see a "Add entree" button:
        * When pressed a modal will appear to add my dish name, description, price, and image.

## Read dishes
  * I will be able to visit my restaurant page and see my dishes that the restaurant owner added.

## Update dish
  * As a logged in user, who is a restaurant owner, I want to be able to update a dish for my restaurant
    * When I am viewing my restaurant page:
      * I will be able to click the dish's "details" button:
        * When pressed a modal will appear that has an edit button -- when clicked a modal will appear to edit my dish's name, description, price, and image.

## Delete dish
  * As a logged in user, who is a restaurant owner, I want to be able to delete a dish for my restaurant
    * When I am viewing my restaurant page:
      * I will be able to click the dish's "details" button: 
        * When pressed a modal will appear that has a delete button -- when clicked a modal will appear to confirm my dish's deletion.
 


# Orders (Future Feature)

## Create an Order
* As a logged in user, I want to be able to create an order from a restaurant.
  * When I am on the "Home" page:
    * I can search for restaurants near me.
    * I can search for restaurants by cuisine.
      * So I can order any displayed dish from a restaurant page.

## Read an Order
* As a logged in user, I want to be able to view the order I placed from the restaurant I chose.
  * When I am on the "Orders" page:
    * I can see my current order/past orders

## Update an Order
* As a logged in user, I want to be able to update my order I placed from the restaurant I chose.
  * When I am on the "Orders" page:
    * I can click "Update" to edit my order I placed as long as it is within 5 minutes of when I placed my order.
     

## Delete an Order
* As a logged in user, I want to be able to delete my order I placed from the restaurant I chose.
  * When I am on the "Orders" page: 
    * I can click "Cancel Order" as long as it is within 5 minutes of when I placed my order.
      * The order will be deleted when I click "Cancel order"
        * There may also be a fee to cancel my order after I placed it.
    * I cannot cancel an order that has been placed over 5 minutes ago.




