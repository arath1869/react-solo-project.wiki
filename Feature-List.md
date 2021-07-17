
# Features MVP

## Hosting on Heroku
* Our application will be able to be deployed and will be serviceable through Heroku.

## Sign up / Login / User Authentication 
* Our application's users will be able to sign up with a username and password.
* Usernames and Emails will be unique, meaning no one else can have the same username or email (validations are set in place to ensure this).
* Users will login using their username and password through an authentication service.

## Authorization
* Features that are only available once the user logs in:
  * Editing their profile.
  * Make, update and delete reviews.
  * Post a new drink.
  * Delete a drink they have previously posted.
  * View feed.

* DEMO user
  * This feature to allow a new user to test the website functionality without having to sign up.
  * The demo user will have limited authorization to certain features.

## Reviews 
* Logged in users
  * Can create, edit and delete reviews.
* Users that are not logged in
  * Can view reviews and view drink pages as well as user profiles.
* All users can
  * View other users review(s).
  * View drinks.
 
## Ratings
* For rating a post, logged in users can do the following:
  * Create a rating for a drink.
  * Edit their rating for a drink.
* All users can view reviews on a drink.
* All users can view the average rating for a drink.

## Drink Page
* Any user can access the page for a specific drink:
  * View most recent drink reviews.
  * Be able to click on a username to be redirected to their profile page.
* When logged in, user will be able to:
  * Make a review and rating for a drink.

## Review feed (home page)
* When logged in, user will be able to:
  * View most recent drink reviews.
  * Make a review for a drink.
* When not logged in, user will be able to:
  * View most recent drink reviews.

## Search (home page)
* Any user can do the following:
  * Make a search for a specific drink.
  * Have that drink show up as a viewable page and view all reviews and ratings.

