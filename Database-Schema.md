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
| id              | int       | not null, primary key |
| username        | varchar   | not null              |
| email           | email     | not null              |
| hashed_password | varchar   | not null              |
| createdAt       | timestamp | not null              |
| updatedAt       | timestamp | not null              |

## bookings
| bookings  | data type | details               |
|-----------|-----------|-----------------------|
| id        | int       | not null, primary key |
| beeId     | int       | not null, foreign key |
| userId    | int       | not null, foreign key |
| startDate | datetime  | not null              |
| endDate   | datetime  | not null              |
| createdAt | timestamp | not null              |
| updatedAt | timestamp | not null              |
* `beeId` references `bees` table
* `userId` references `users` table

## images
