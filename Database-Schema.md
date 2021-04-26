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
| organizerId | string    | not null, foreign key |
| description | text      | not null              |
| image       | string    | not null              |

## `groupMembers`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| groupId     | integer   | not null, foreign key |
| userId      | integer   | not null, foreign key |

## `groupCalendars`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| eventId     | integer   | not null, foreign key |
| groupId     | integer   | not null, foreign key |

## `comments`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| eventId     | integer   | not null, foreign key |
| userId      | integer   | not null, foreign key |
| body        | string    | not null              |

## `events`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| detailsTime | string    | not null              |
| detailsBody | text      | not null              |
| image       | string    | not null              |
| groupId     | integer   | not null, foreign key |
| hostId      | integer   | not null, foreign key |

## `eventAttendees`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| eventId     | integer   | not null, foreign key |
| userId      | integer   | not null, foreign key |