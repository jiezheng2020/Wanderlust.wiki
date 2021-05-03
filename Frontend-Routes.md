# Frontend Routes

## /

### Home Page 

This page displays the default home screen to unauthorized users with a nav bar to different links such as Login and SignUp. Authorized users will have the links replaced with a "Start a new group" button, a user profile and Logout button.

* `GET /`

## /authorized

### Authorized Home Page 

This page displays the default home screen to authorized users with a nav bar. Authorized users will have a "Start a new group" button, a user profile and Logout button.

* `GET /authorized`

## /signup

### Sign Up Modal

This page will render a modal for a user to create an account

* `GET /signup`
* `POST /signup`

## /login

### Login page

This page will render a form for a user to log into an existing account

* `GET /login`
* `POST /login`

## /events

### Events Page

This page displays all the events to any user

* `GET /events/all`

## /event

### Specific Event Page

This page displays a specific event to all users. Logged in users can join the event as well as add, edit, and delete comments.

* `GET /events/:id`
* `POST /events/:id`
* `PUT /events/:id`
* `DELETE /events/:id`

## /groups

### Groups Page

This page displays all the groups to any user

* `GET /groups/all`

## /group 

### Specific Group Page

This page displays a specific group to all users. Logged in users can join the group.

* `GET /group/:id`
* `POST /group/:id`

## /user-profile

### User Profile

This page displays a user profile page. The page renders events/groups the users are apart of or own. Users can delete groups or events they are listed as a attendee/member.

## /group 

### Specific Group Page

This page displays a specific group to all users. Logged in users can join the group.

* `GET /user-profile`
* `DELETE /user-profile`