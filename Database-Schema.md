# Database Schema


## users
| users           | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | varchar   | not null              |
| profilePicUrl   | varchar   |                       |
| email           | email     | not null              |
| hashed_password | varchar   | not null              |
| createdAt       | timestamp | not null              |
| updatedAt       | timestamp | not null              |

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
| userId    | integer   | not null, foreign key |
|description| varchar   |                       |
| details   | varchar   |                       |
| createdAt | timestamp | not null              |
| updatedAt | timestamp | not null              |
* `userId` references `users` table

## bookings
| bookings  | data type | details               |
|-----------|-----------|-----------------------|
| id        | integer   | not null, primary key |
| beeId     | integer   | not null, foreign key |
| userId    | integer   | not null, foreign key |
| startDate | datetime  | not null              |
| endDate   | datetime  | not null              |
| beeName   | varchar   | not null              |
| location  | varchar   | not null              |
| price     | number    | not null              |
| totalPrice| number    | not null              |
| createdAt | timestamp | not null              |
| updatedAt | timestamp | not null              |
* `beeId` references `bees` table
* `userId` references `users` table

