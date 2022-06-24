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
| createdAt | timestamp | not null              |
| updatedAt | timestamp | not null              |