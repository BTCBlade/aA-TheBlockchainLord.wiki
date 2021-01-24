TheBlockchainLord backend is implemented using Express API Routes. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

# Portfolios
Endpoint for retrieving user specific portfolio data:

* [Retrieve Portfolio](https://github.com/BTCBlade/aA-TheBlockchainLord/wiki/API-Documentation#retrieve-portfolio):GET `/api/portfolios/:id`
* [Update Portolio](https://github.com/BTCBlade/aA-TheBlockchainLord/wiki/API-Documentation#update-portfolio):PUT `/api/portfolios/:id`

## Retrieve Portfolio
Gets all the assets, stocks, crypto associated with a user's portfolio
|  Parameter  |   Type  |              Description              |              Notes             |
|:-----------:|:-------:|:-------------------------------------:|:------------------------------:|
| portfolioId | int     | id of user the portfolio belongs to   | userId on redux store.session  |

## Update Portfolio
Updates the assets belonging to a user's portfolio
|  Parameter  |   Type  |              Description              |              Notes             |
|:-----------:|:-------:|:-------------------------------------:|:------------------------------:|
| portfolioId | int     | id of user the portfolio belongs to   | userId on redux store.session  |
* updates the PortfolioAssetsJoins table, finds all entries `where` `portfolioId`, and then compares with controlled display

