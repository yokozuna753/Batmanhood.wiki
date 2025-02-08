Resource: [template](https://docs.google.com/spreadsheets/d/1en4uay-kDwNwSGyOWcFOPcw1cFblJuqI7S_jms5tii0/edit?gid=1971733224#gid=1971733224)

## Watchlist

### Watchlist Components
* Watchlist Page
* Watchlist Unit (rendered on landing page too)
* Watchlist Options Button (rendered on each watchlist bar in unit + watchlist item on page)
* Choose Watchlist Type Modal
* Create/Edit List Modals
* Select List Modal

### Watchlist Components' Dependencies

Routes
1. Watchlist feature depends on the following routes:
1. GET current user's watchlists to display stock attribution modal options and watchlists in the watchlist component.
1. GET watchlists where stockid exists to preselect attribution modal boxes
1. POST stock to current user's watchlist(s) in attribution modal
1. DELETE stock from current user's watchlist(s) in attribution modal
1. DELETE an entire watchlist to drop a watchlist
1. GET all stocks in a watchlist to populate the watchlist component
1. GET stock details by id to populate a watchlisted stock subcomponent

External Components
1. Stock performance chart