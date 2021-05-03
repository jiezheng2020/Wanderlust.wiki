# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Events

* All users can see a list of all events.

  * `GET /events/all`

## Accessing Event Features

* All users can see a specific event's description, host, and list of attendees
* Authorized users will be able to join an event, unauthorized users will not have this feature

  * `GET /events/:id/`
  * `POST /events/:id/`


## Groups

* All users can see a list of all groups

  * `GET /groups/all`

## Accessing Group Features

* All users can see a specific group's description, organizer, members, as well as upcoming events
* Authorized users will be able to join a group, unauthorized users will not have this feature

  * `GET /groups/:id/`
  * `POST /groups/:id/`


## Comments 

* Authorized users will be able to add, edit, and delete a comment on a specific event, unauthorized users will not have this feature

  * `GET /event/:id/`
  * `POST /event/:id/`
  * `PUT /event/:id/`
  * `DELETE /event/:id/`

## User Profile

* Authorized users will be able to view their profile, and unjoin and event or group they're in

  * `DELETE/user-profile/`



