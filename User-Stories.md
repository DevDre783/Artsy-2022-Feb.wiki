# Users
## Sign Up
  * As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the /signup page:
      * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
        * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid 
        entries.

## Log In
  * As a registered user, I want to be able to login to the website via a login form.
     * When I'm on the /login page:
       * I would like to be able to enter my email and password on a clearly laid out form.
       * I would like the website to log me in upon successful completion of the log-in form.
         * So that I can seamlessly access the site's functionality
     * When I enter invalid data on the log-in form:
       * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid 
         entries (except my password).
         * So that I can try again without needing to refill forms I entered valid data into.

## Demo User 
  * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out 
  * As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
      * I can log out of my account and be redirected to the splash page.
        * So that I can easily log out to keep my information secure.

# Listings 
## Create Listings
  * As a logged in user, I want to be able to create new listing for my digital art.
    * When I'm on the /listings/new page: 
      * I can enter a title for my Listing, price, URL and description and submit this form.
        * I should have a new listing displayed dynamically. 

## View Listings
  * As a logged in user, I can view my created listings and have access to them.
  * Clicking on a listing will show me a the Listing detail page, endpoint /listings/:id

## Update Listings
  * As a logged in user, I can update my listings so that I can change the title, price, and description of it.
  * On the /listings page, there is an edit button next to each listing where upon clicking, I can enter in a new/updated title, price, description in the input field and submit.
  * Upon submit, the updated listing should be dynamically updated.

## Delete Listings
  * As a logged in user, I can remove my listings so I can delete and organize
  * On the /listings page, there is a delete button next to each listing 
  * Clicking the delete button should dynamically remove the specified listing off the site
endpoint /listings/:id/delete

# Comments
## Read
  * As a user, I can navigate to a specific listing page and view its comments so that I can read comments for that specific art listing.
  * On the specific listing page there should be a comments section that has a list of comments. 
  * For each comment, there should be a username, the comment itself, and a timestamp displayed. 

## Create comments
  * As a logged in user, I can navigate to a specific listing page and add a comment to that listing so that I can express my opinions on the specific listing and let other users read it.
  * On the specific listing page there should be a "Leave a comment Form" button where I can write and submit my comments.
  * Upon submission, I should see my comment rendered dynamically

## Update comments
  * As a logged in user, I can navigate to a specific listing detail page and update my comments for that listing so that I can modify my opinions on the specific listing and let other users read it.
  * On the specific listing detail page there should be an edit button next to my comments.
  * When I click on it, it should open up a text area with my original comment text in the input ready to edit.
  * Upon submission, I should see my comment updated dynamically

## Delete comments
  * As a logged in user, I can navigate to a specific listing page and delete my comment(s) for that listing so that I can delete my opinions on the specific listing and so other users cannot read it.
  * On the specific listing page there should be a delete button next to my comment.
  * When I click on it, I should see the comment dynamically delete