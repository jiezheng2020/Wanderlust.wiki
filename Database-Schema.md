# **Database Schema**

## `users`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | string    | not null, unique      |
| email          | string    | not null, unique      |
| hashedPassword | string    | not null              |
| image          | string    | not null              |

## `groups`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
| location    | string    | not null              |
| organizerId | string    | not null              |
| description | text      | not null              |
| image       | string    | not null              |

## `groupMembers`
## `groupCalendars`
## `comments`
## `events`
## `eventAttendees`