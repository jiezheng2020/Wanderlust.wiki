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
## `groupMembers`
## `groupCalendars`
## `comments`
## `events`
## `eventAttendees`