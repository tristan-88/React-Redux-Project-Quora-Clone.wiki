# FRONTEND ROUTES and FUNCTIONALITY
***

## `/` 
* Splash page for the app, grab attention and have links to `login/signup`, directions to browse website and other general webpage links.

***

## `/home`
* Home Page, where the users can see most recent cards pages and will be the path `sign-up/log-in` users will be taken after signing up/logging in. 

***

## `/mgtcards/:id`
* Page where is features single card, with details, name, comments about the card and answers to those comments
* Renders the` MgtCardPage `component.

***

## `/mgtcards/:id/comment/new`
* Renders the `CommentForm` component.
* Its where users can post their comments

***

## `/mgtcards/:id/comment/:id/answer/new`
* Renders the `AnswerForm` component.
* Its where the user can post their answer about a comment the correspond to a particular mgt-card page.