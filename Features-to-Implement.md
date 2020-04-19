
Player Red and Blue and Host/Promoted Players
1. Basic functions rotate, rotate backwards, Start turn, pass, score, Switch Turns. 



Host and Promoted Players

2. Choose the size of the deck (MAX 70 card deck. A deck of 70+ cards cannot be spawned)
3. Choosing the Deck (drop down menu of decks?) (GetAllDecks) (GET request) (Decks with 50 cards or less shouldn't be in the drop down menu)
Decks under 50 cards are hidden by default. A checkbox can be created in order to see all decks. 
The Deck is retrieved by the "Decktoken". Make sure this is what is gathered when a user selects the deck in the drop down menu.

(https://platypuseggs.com/VerbatimService.svc/GetAllDecks)

SpawnedDeck GetDeckWithSteamIdsAndToken(string DeckSize, string Token, List<string> SteamIDs);

GetAllDecks();
SearchForDeck(string Query)


4. Choosing how many cards you discard and deal (Discard max limit should coincide with the 70 card limit). 
5. Randomizing players seats
6. Changing scores 
 

Clock Interface
Movable
Host, Promoted, Red, and Blue can Pause/Play the clock. 
Resetting the clock back to the Rounds max time. Round 1 (60 seconds) Round 2 (30 seconds) Round 3 (1 minute). 

