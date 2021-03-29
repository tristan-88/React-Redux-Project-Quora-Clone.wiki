# **API DOCUMENTATION** - Routes and Functionality
***

## `Auth Middlewares`

### `/api/set-token-cookie`
* Sets cookies for auth for user has valid login data and user who signed up.

### `/api/restore-user`
* restore authenticate user with valid password + login.

### `/api/require-auth`
* requires authenticated user before accessing rest of site.

***

## `/api/session`

### `POST `
* Log in and creates a session token.

### `GET`
* Current session by current log-in user.

### `DELETE`
* Log out by deleting session.

***

## `/api/user`

* Sign Up and creates a session token.

***

## `/api/mgt-cards/:id`

### `GET`
* To view a `mgtCard` page.

***

## `/api/mgt-cards/:id/comment`

### `POST`
* Create a new comment on a `mgtCard` page.

## `/api/mgt-cards/:id/comment/:id`

### `PUT`
* Update a `comment` made on that particular mgtCard page.

### `DELETE`
* Delete a `comment` by that user.

***

## `/api/mgt-cards/:id/comment/:id/answercomment`

### `POST`
* Post a new `answerComment` on a `comment`.

***

## `/api/mgt-cards/:id/comment/:id/answercomment/:id`

### `PUT`
* Updated an `answerComment` made by that user.

### `DELETE`
* Delete an `answerComment` made by that user.




