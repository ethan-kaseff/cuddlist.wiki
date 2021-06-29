# User-facing routes

## `/users/register`

This page displays a register form.

* `GET /users/register`
* `POST /users/register`

## `/`

This page gives the option to log in at the top right and displays five movies for each genre and a grouping for highly rated. There will be a navigation bar with login/signup or logout buttons. Each movie will have stars to create/edit a review and the ability to see the number of reviews and average rating of each movie. 

* `GET /`
* `POST /login`

## `/movie`

This page shows the information for each movie and the reviews will be underneath. 

* `GET /movie/:id`

## `/profile`

This is the users profile page and will show that user's collections and reviews. User's will have the option to delete their profile. 

* `GET /profile/:id`
* `DELETE /profile/:id`

## `/review`

This page displays a form with which a logged in user can craft/edit/delete a Review, as well as a navigation bar with login/signup or logout buttons.

* `GET /review`
* `POST /review`
* `PUT /review/:id`
* `DELETE /review/:id`

## `/collection`

This page displays a form with which a logged in user can craft/edit/delete a Collection, as well as a navigation bar with login/signup or logout buttons.

* `GET /collection`
* `POST /collection`
* `PUT /collection/:id`
* `DELETE /collection/:id`
