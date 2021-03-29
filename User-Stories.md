# Sign Up
 * As an unregistered user, I want to be able to create an account using a sign up form.
   * While on the `/signup` page:
      * I want to be able to input my email, username, and preferred password into the sign up form.
      * I want the website to log in me in after successfully completing the sign up form.
          * So that I can access the sign-in users functionality.
   * When I enter invalid data on the sign up form:
      * I would like to be informed of any invalid inputs and have the form repopulate my previous valid inputs (with the exception of my password).
          * So that I can re-attempt the form validation process without having to re-enter valid data.

# Log In
 * As a registered user, I want to be able to log in with a login form.
   * While on the `/login` or `/signup` or `/` page:
      * I would like to be able to enter my username and password on a form.
      * I want the website to log in me in after successfully inputting valid information.
           * So that I can access the registered users functionality.
    * When I enter invalid data on the log in form.
      * I would like to be informed of any invalid inputs and have the form repopulate my previous valid inputs (with the exception of my password).
           * So that I can reattempt the form validation process without having to re-enter valid data.

# Demo User
 * As an unregistered user, I want to be able to easily locate the demo button on the `/signup` `/` index page and `/login` pages so I can be allowed to use the site without the need of having to register or log in.
    * When I'm on the `/` or `/signup` or `/login` pages:
        * I can click on a Demo User button to log me in and allow me access as a registered user.
             * So that I can demo the site's features and functionality without being hindered by additional registration requirements.

# Log Out
 * As a logged in user, I want an easy accessible logout button on the nav bar.
     * While on any page of the site:
        * I can easily logout and be redirected back to the splash page.
             * So that I can easily log out and keep my information secure.

# Comment
  ### Create a Comment
 * As a logged in user, I want to be able to post new Comment on a Mgt-Card page.
     * When I'm on the `/mgtcard/:id/comment/new` page:
        * I can write and submit a new Comment.
           * So that I can ask comment on a specific Mgt-Card page to share my thoughts and feelings about that particular card.

  ### Viewing Comment
  * As a logged in or logged out user, I want to be able to view a selection of the most Mgt-Cards.
     * When I'm on the `/Home` page:
        * I can view the ten most recently added Mgt-Cards and Pages corresponding to those cards.
             * So that I can browse through all the Mgt-Cards Pages.
  * As a logged in or logged out user, I want to be able to view a specific Mgt-Card page and its associated Comments and Answers.
     * When I'm on the `/mgtcards/:id` page:
        * I can view the content of the Mgt-Card page, associated Comments about that card and any Answers to those Comments.
             * So that I can read the comments and answer as well as see the Card detail of that selected Mgt-Card.
        * I can post an answer to the associated comment on the associated Mgt-Card page if I'm a registered user.
             * So that I can answer a comment and share my thoughts and feeling about that subject. 
  ### Updating Comment
  * As a logged in user, I have the capability to edit my Comment by clicking an Edit button paired with the Comment.
     * When I'm on the `/mgtcards/:id/` or `/mgtcards/:id/comment/:id/edit` pages:
        * I can press "Edit" to make lasting changes to Comment that I have written.
             * So that I can trim, add-on as I desired on the Comment that I created and fixed any error if need be.

 ### Deleting Comment
 * As a logged in user, I want to have the ability to delete my Comment by clicking a Delete button associated with the Comment.
    * When I'm on the `/mgtcards/id` page:
         * I can click "Delete" to permanently delete a Comment that I have posted.
              * So that when I realize I shouldn't have publicly said something or think it has lost its relevancy, I can easily remove it.

# Searching a Mgt-Card.
 * As a logged in or logged out user, I want the ability to search for a specific Mgt-Card.
    * When I'm on any page:
         * I can search using the NavBar.
              * So that I can find specific Mgt-Card.
