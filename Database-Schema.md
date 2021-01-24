Schema for PostgreSQL using Sequelize ORM

![TheBlockchainLord Database Schema](https://drive.google.com/file/d/1EeFKL4WP82bgMPLoX_fL1DrSpkBztrnB/view?usp=sharing)

## Users

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| username       | string         | not null, unique, 30 chars or less |
| email          | string         | not null, unique, 255 chars or less|
| hashedPassword | string         | not null, STRING.BINARY            |
| createdAt      | datetime       | not null                           |
| updatedAt      | datetime       | not null                           |

### Model Associations:
* Sequelize `User` `hasMany` `models.Watchlists`
* Sequelize `User` `hasMany` `models.Portfolios`
### Other details
* `hashedPassword` - type of STRING.BINARY in sequelize

## Watchlists

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| name           | string         | not null, unique, 64 chars or less |
| userId         | int            | not null, references Users table.  |

