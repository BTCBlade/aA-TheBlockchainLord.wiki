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
* Sequelize `User` `hasMany` `models.Watchlist`
* Sequelize `User` `hasMany` `models.Portfolio`
### Other details
* `hashedPassword` - type of STRING.BINARY in sequelize


## Watchlists

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| name           | string         | not null, 64 chars or less                   |
| description    | string         | 512 chars or less                  |
| userId         | int            | not null, references Users table.  |

### Model Associations:
* Sequelize `Watchlist` `belongsTo` `models.User`
* Sequelize `Watchlist` `belongsToMany` `models.Asset` `through` `WatchlistAssetsJoins`
* or Sequelize `Watchlist` `hasMany` `models.Asset`

## Portfolios

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| name           | string         | 64 chars or less                   |
| description    | string         | 512 chars or less                  |
| createdByUserId| int            | not null, references Users table.  |
| followedByUsers| array          |                                    |

### Model Associations:
* Sequelize `Portfolio` `belongsTo` `models.User`
* Sequelize `Portfolio` `hasMany` `models.Asset`


## Assets

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| symbol         | string         | not null, unique, 8 chars or less  |
| fullName       | string         | not null, 64 chars or less         |
| assetDetails   | json           |                                    |
| assetCategories| array          |                                    |
| backupUSDPrice | numeric(8,2)   |                                    |

### Model Associations: 
* Sequelize `Asset` belongsToMany `models.Portfolio` `through` `PortfolioAssetsJoins`
* Sequelize `Asset` belongsToMany `models.Watchlist` `through` `WatchlistAssetsJoins`


## WatchlistAssetsJoins

| Attribute Name | Attribute Type |             Constraints              |
|:--------------:|:--------------:|:------------------------------------:|
| id             | int            | not null, primary key                |
| watchlistId    | int            | not null, references Watchlists table|
| assetId        | int            | not null, references Assets table    |

### Model Associations:
* This is the `Watchlist` - `Asset` joins table, associations are taken care of in those associations


## PortfolioAssetsJoins

| Attribute Name | Attribute Type |             Constraints              |
|:--------------:|:--------------:|:------------------------------------:|
| id             | int            | not null, primary key                |
| portfolioId    | int            | not null, references Watchlists table|
| assetId        | int            | not null, references Assets table    |

### Model Associations:
* This is the `Portfolio` - `Asset` joins table, associations are taken care of in those associations

