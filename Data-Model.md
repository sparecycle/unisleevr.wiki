Discussion here https://github.com/nickzou/unisleevr/issues/11

* Card Data Table - all card objects that get uploaded to the app with reference ids
> CardID, ... other columns TBD
* Deck Table - all deck objects 
> DeckID, UserID, Commander(s) [1-2 CardIDs], SharedPoolID, Color Identity
* Shared Card Pool Table - all shared pools 
> SharedPoolID, UserID, [CardIDs]
* User Table - all users 
> UserID, Auth info?, [DeckIds], SharedPoolID, Profile info?