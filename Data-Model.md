Discussion here https://github.com/nickzou/unisleevr/issues/11

* table 1 (card data)- all card objects that get uploaded to the app with reference ids
* table 2 (deck data) - all deck objects - an individual deck will reference a userID, 1-2 cardIDs for the commander, and a sharedpoolID
* table 3 (shared pool data) - all shared pools - an individual card pool will reference userID and all cardIDs for that pool
* table 4 (user data) - all users - userID, profile data, sharedpoolID, deckIDs