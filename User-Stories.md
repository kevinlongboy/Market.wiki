_The needs of Market's average user, from their perspective._

---

## Contents
1. [Users](https://github.com/kevinlongboy/Market/wiki/User-Stories#users)
2. [Shopping Cart/Orders](https://github.com/kevinlongboy/Market/wiki/User-Stories#shopping-cartorders)
3. [Reviews](https://github.com/kevinlongboy/Market/wiki/User-Stories#reviews)

---

## Users

### Sign Up

_As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form modal._

* When I'm on the `/signup` modal:
  * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the sign-up form.
    * So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form modal:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

### Log In

_As a registered and unauthorized user, I want to be able to log in to the website via a log-in form modal._

* When I'm on the `/login` modal:
  * I would like to be able to enter my email and password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the log-in form.
    * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-in form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log Out

_As a logged in user, I want to log out via an easy to find log out button on the navigation bar._

* While on any page of the site:
  * I can log out of my account and be redirected to the Flickr Splash Page.
    * So that I can easily log out to keep my information secure.

### Demo User

_As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` modals to allow me to visit the site as a guest without signing up or logging in._

* When I'm on either the `/signup` or `/login` modals:
  * I can click on a Demo User button to log me in and allow me access as a normal user.
    * So that I can test the site's features and functionality without needing to stop and enter credentials.

---

## Shopping Cart/Orders

### View Cart 
_As a logged-in user, I would like to be able to view the contents of my cart_
* While on any page of the site:
  * I can click on the cart-icon in the navigation bar and be redirected to the dedicated '/cart' page
    * So that I can view the items in my shopping cart, the quantity of each item, and the current subtotal of my order

### Add Items to Cart
_As a logged-in user, I would like to be able to add items to my shopping cart_
* While on any a product page for an item:
  * I can review the details of the item and click on the "add to cart" button
    * To add the item to my shopping cart

### Remove Items from Cart
_As a logged-in user, I would like to be able to remove items to my shopping cart_
* When I'm on `/cart` page
  * I can review the contents and current subtotal of my shopping cart
    * As well as easily remove any items I no longer want, by clicking the "Remove from Cart" button

### Checkout
_As a logged-in user, I would like to be able to purchase the contents in my shopping cart_
* When I'm on `/cart` page
  * I can review the contents of my cart again one last time
    * Then proceed to POS by clicking the "Continue to Checkout" button, where I can finalize the order

---

## Reviews

### View Reviews 
_As a logged-in user, I would like to be able to read reviews for any and all products available on the site_
* When I am on any given product page
  * I can read reviews that other users have written for that product 
    * As well as read a review that I may have written for that product myself

### Write Reviews
_As a logged-in user, I would like to be able to share my opinions about any product I've purchased in the past_
* When I am on a product page or in my 'Account' page
  * I can see if I've purchased the item before
    * Then click a "Write a Review" button to write my review

### Edit Reviews
_As a logged-in user, I would like to be able to modify any reviews I have written in the past_
* When I am in my 'Account' page
  * I can see all of the reviews I've posted in the past
    * Then click on "Edit Review" to update the rating and comments I've shared about the product previously

### Delete Reviews
_As a logged-in user, I would like to be able to delete any reviews I have written in the past_
* When I am in my 'Account' page
  * I can see all of the reviews I've posted in the past
    * Then click on "Delete Review" to permanently delete any review I no longer wish to shared about any given product I've purchased in the past