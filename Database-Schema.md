# Database Schema

## bees
| bees      | data type | details               |
|-----------|-----------|-----------------------|
| id        | integer   | not null, primary key |
| name      | varchar   | not null              |
| address   | varchar   | not null              |
| city      | varchar   | not null              |
| state     | varchar   | not null              |
| country   | varchar   | not null              |
| price     | decimal   | not null              |
| imageUrl  | varchar   | not null              |
| createdAt | timestamp | not null              |
| updatedAt | timestamp | not null              |

## users
| users           | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | varchar   | not null              |
| email           | email     | not null              |
| full_name       | varchar   | not null              |
| hashed_password | varchar   | not null              |
| createdAt       | timestamp | not null              |
| updatedAt       | timestamp | not null              |

## bookings
| bookings  | data type | details               |
|-----------|-----------|-----------------------|
| id        | integer   | not null, primary key |
| beeId     | integer   | not null, foreign key |
| userId    | integer   | not null, foreign key |
| startDate | datetime  | not null              |
| endDate   | datetime  | not null              |
| createdAt | timestamp | not null              |
| updatedAt | timestamp | not null              |
* `beeId` references `bees` table
* `userId` references `users` table

## images
| reviews   | data type | details               |
|-----------|-----------|-----------------------|
| id        | integer   | not null, primary key |
| userId    | integer   | not null, foreign key |
| beeId     | integer   | not null, foreign key |
| review    | text      | not null              |
| rating    | int       | not null              |
| createdAt | timestamp | not null              |
| updatedAt | timestamp | not null              |
* `userId` references `users` table
* `beeId` references `bees` table