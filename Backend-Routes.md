# With Basic Features

## `/cuddler`

These routes are for the creation, retrieval, editing and deleting of cuddler profiles. 

* `POST /cuddler`
* `GET /cuddlers/:id`
* `PUT /cuddler/:id`
* `DELETE /cuddler/:id`

## `/client`

These routes are for the creation, retrieval, editing and deleting of client profiles. 

* `POST /clients`
* `GET /clients/:id`
* `PUT /clients/:id`
* `DELETE /clients/:id`

## `/session-requests`

These routes are for the creation, retrieval, of session requests. 

* `POST /session-requests`
* `GET /session-requests/:client_id`
* `GET /session-requests/:cuddler_id`

## `/messages`

These routes are for the messages. They are for creation as well as retrieval by user id, and potentially edit and delete as well. 

* `POST /messages`
* `GET /messages/:cuddler_id/:client_id`
* `GET /messages/:client_id`
* `GET /messages/:cuddler_id`
* `PUT /messages/:id`
* `DELETE /messages/:id`
- unsure about editing or deleting them. 

# Bonus Features 

## `/notes`

These routes are for the messages. They are for creation as well as retrieval by user id, and potentially edit and delete as well. 

* `POST /notes`
* `GET /notes/:cuddler_id/:client_id`
* `PUT /notes/:id`
* `DELETE /notes/:id`
