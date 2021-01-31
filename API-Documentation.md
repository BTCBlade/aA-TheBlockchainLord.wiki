TheBlockchainLord backend is implemented using Express API Routes. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

# Watchlists
Endpoint for retrieving user specific Watchlist data:

* [Retrieve Watchlist](https://github.com/BTCBlade/aA-TheBlockchainLord/wiki/API-Documentation#retrieve-watchlist):GET `/api/watchlists/:id`
* [Add an asset to Watchlist](https://github.com/BTCBlade/aA-TheBlockchainLord/wiki/API-Documentation#add-an-asset):POST `/api/watchlists/:watchlistId/`
* [Remove an asset from Watchlist](https://github.com/BTCBlade/aA-TheBlockchainLord/wiki/API-Documentation#remove-an-asset):DELETE `/api/watchlists/:id`

## Retrieve Watchlist
Gets all the assets, stocks, crypto associated with a user's watchlist
|  Parameter  |   Type  |              Description              |              Notes             |
|:-----------:|:-------:|:-------------------------------------:|:------------------------------:|
| watchlistId | int     | id of user the watchlist belongs to   | userId on redux store.session  |

## Add an asset
Updates the assets belonging to a user's watchlist
|  Parameter  |   Type  |              Description              |              Notes             |
|:-----------:|:-------:|:-------------------------------------:|:------------------------------:|
| watchlistId | int     | primary key id of watchlist           | store.loading.watchlistId      |
| assetId     | int     | primary key id of asset               | passed from req.body           |
* updates the WatchlistAssetsJoins table, finds all entries `where` `watchlistId` `assetId` using findOrCreate(), and then update redux store variable `watchlist`

## Remove an asset
Updates the assets belonging to a user's watchlist
|  Parameter  |   Type  |              Description              |              Notes             |
|:-----------:|:-------:|:-------------------------------------:|:------------------------------:|
| watchlistId | int     | primary key id of watchlist           | store.loading.watchlistId      |
| assetId     | int     | primary key id of asset               | passed from req.body           |
* finds in WatchlistAssetsJoins table `where` `watchlistId` `assetId` using destroy(), and then update the redux store if a table entry is removed
