# User-facing routes

## `/login`
### Log in page
This page displays a log in form
* `GET /login`
* `POST /login`
* `POST /demo-user`

## `/logout`
### Logout
* `POST /logout`

## `/sign-up`
### Sign up page
This page displays a sign up form
* `GET /sign-up`
* `POST /sign-up`

## `/`
### Home Page
This page displays the user's journals
* `GET /`
* `POST /`

## `/journals/:id`
### Journal Page
This page displayed the selected journal
* `GET /journals/:id`
* `PUT /journals/:id`
* `DELETE /journals/:id`

## `/entries/:id`
### Entry Page
This page displayed the selected entry
* `GET /entry/:id`
* `PUT /entry/:id`
* `DELETE /entry/:id`