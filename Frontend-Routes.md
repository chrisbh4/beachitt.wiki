# User-facing routes

## `/users/login`

### Log in page

This page displays a log in form

* `GET /users/login`
* `POST /users/login`


## `/users/signup`

This page displays a signup form.

### Sign up page

* `GET /users/signup`
* `POST /users/signup`

## `/`
This page displays the home page, which displays the top 10 most rented properties, top 10 highest rated properties , top 10 cheapest properties, this page also displays a navigation bar with login/signup or logout buttons.Each property is linked to their own rental unit page

* `GET /`

## `/units`

This page displays all rental units that have been posted and are available to be booked.A logged in user can select each rental unit and go on its page as well as a navigation bar with login/signup or logout buttons

* `GET /units`

## `/units/:id`
This page displays an individual rental unit page. The page will also displays a navigation bar with login/signup/logout buttons. The page also displays the dates that the rental property is  booked , a description of the rental property , images and reviews, for logged in Users a form is displayed for bookings.Also will render a edit button for logged in User’s that own the rental unit
* `GET /units/:id`
* `POST /units/:id/users/:id`
* `PUT /units/:id/users/:id`
* `DELETE /units/:id`

## `/units/new/:id`

This page displays a new rental unit form for logged in Users only. Will also display a navigation bar with login/signup/logout buttons.

* `GET /units/new/:id`
* `POST /units/new/:id/users/:id`

## `/reviews/units/:id
This page displays reviews for the specified rental unit. Also displays a navigation bar with login/signup/logout buttons.Logged in users can post/edit/delete their own reviews for that individual rental unit.

* `GET /reviews/units/:id`
* `POST /reviews/units/:id`
* `PUT /reviews/:id`
* `DELETE /reviews/:id`

