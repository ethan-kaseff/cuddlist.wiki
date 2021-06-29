## `/`

This is the main page of the site with information about what the site is and the ability to search for Cuddlers in your area. 

* `GET /`

## `/register`

This page displays a register form.

* `GET /register`
* `POST /register`

## `/login`

This page displays a login form.

* `GET /login`
* `POST /login`


## `/cuddlers/:id`

This page shows the profile and relevant information for each cuddler. 

* `GET /cuddlers/:id`

## `/session-requests`

This page displays a session request form.

* `GET /session-request`
* `POST /session-request`

## `/dashboard`

This is the users personal dashboard page. All users will have access to their own personal information and the ability to change it. If it is a client it will show the session requests they have sent and their statuses. If it is a Cuddler it will show session requests that were sent to them

* `GET /profile/:id`
* `DELETE /profile/:id`
* `GET /session-requests/:client_id`
* `GET /session-requests/:cuddler_id`

## `/messages`

This page displays all of the users messages. 

* `GET /messages `
* `POST /review`
* `PUT /review/:id`
* `DELETE /review/:id`

## `/notes`

This page displays a form with which a logged in user can craft/edit/delete a Collection, as well as a navigation bar with login/signup or logout buttons.

* `POST /notes`
* `GET /notes`
* `GET /notes/:cuddler_id/:client_id`
* `PUT /collection/:id`
* `DELETE /collection/:id`
