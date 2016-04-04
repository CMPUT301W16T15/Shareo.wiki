Here are all the use cases for our application. Tests for the use cases can be found in the src/app/src/androidTest/java/cmput301w16t15/shareo folder. Each use case will also be listed with the relevant class file for tests.

# Template

| </u>Use Case 1.1</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | name |
| <b>User Stories</b>  | relevant user stories |
| <b>Actors</b>        | actor1<br>actor2 |
| <b>Goal</b>          | goal |
| <b>Trigger</b>       | trigger |
| <b>Precondition</b>  | precondition |
| <b>Postcondition</b> | postcondition |
| <b>BasicFlow</b>     | <b>1</b> step1 |
|                      | <b>2</b> step2 |
|                      | <b>3</b> step3 |
|                      | ... |
| <b>Exceptions</b>    | <b>1</b> exception with step 1 |
|                      | <b>2</b> exception with step2 |
|                      | <b>3</b> first exception with step3 |
|                      | <b>3.1</b> second exception with step3 |
|                      | ... |
| <b>Test Class</b>    | TestClassName |

# Things
| </u>Use Case 1.1</u> |      |
| -------------------- | ---- |
| <b>Name</b>          | AddGame |
| <b>User Stories</b>  |US 01.01.01 |
|                      |US 08.01.01 |
| <b>Actors</b>        | Owner |
| <b>Goal</b>          | Owner adds a game to their games list with Name, Price per day, Key word, Description.|
| <b>Trigger</b>       | Owner chooses the Add Game option |
| <b>Precondition</b>  | Owner has authenticated successfully with the server. |
| <b>Postcondition</b> | On success, the game is added to the owner's game list and server|
| <b>BasicFlow</b>     | <b>1</b> Owner chooess Add Game option |
|                      | <b>2</b> System prompts the owner for the game name, number of players, game genre, game keywords, price per day, game description |
|                      | <b>3</b> Owner adds the game. |
|                      | <b>4</b> System stores the game on the server. |
|                      | <b>5</b> System re-directs owner to his game list page. |
| <b>Exceptions</b>    | <b>3a</b> Game name is missing |
|                      | <b>3.1a</b> System notifies owner to fill out the game name |
|                      | <b>3.2a</b> If successful, go to step 4. |
|                      |
|                      | <b>3b</b> Number of players is missing  |
|                      | <b>3.1</b> System notifies owner to fill out the number of players. |
|                      | <b>3.2</b> If successful, go to step 4. |
|                      | 
|                      | <b>3c</b> Game genre is missing |
|                      | <b>3.1c</b> System notifies owner to fill out the game genre. |
|                      | <b>3.2c</b> If successful, go to step 4. |
|                      |
|                      | <b>3d</b> Game keywords are missing |
|                      | <b>3.1d</b> System notifies owner to fill out the game keywords. |
|                      | <b>3.2d</b> If successful, go to step 4. |
|                      |
|                      | <b>3e</b> Game description is missing |
|                      | <b>3.1e</b> System notifies the owner to fill out the game description |
|                      | <b>3.2e </b> If successful, go to step 4. |
|                      | <b>4</b> Owner has no connection to the server. |
|                      | <b>4.1</b>  A "cannot connect to server" message is displayed |
|                      | <b>4.2</b> System stores the game on the owner's local system. |
|                      | <b>4.3</b> System re-directs owners to his game list page. |
| <b>Test Class</b>    | TestAddGame |
https://github.com/CMPUT301W16T15/Shareo/blob/master/src/app/src/androidTest/java/cmput301w16t15/shareo/ThingsTest.java



| </u>Use Case 1.2</u> |      |
| -------------------- | ---- |
| <b>Name</b>          | ViewGameList   |
| <b>User Stories</b>  | US 01.02.01 |
| <b>Actors</b>        | Owner |
| <b>Goal</b>          | view all his/her games with some details, such as name, price, genre and key word|
| <b>Trigger</b>       | Owner wants to see his/her game inventory|
| <b>Precondition</b>  | the owner has logged in |
| <b>Postcondition</b> | On success, the owner can see a list of his/her games |
| <b>BasicFlow</b>     | <b>1</b> Owner chooess the Inventory option |
|                      | <b>2</b> System shows a listView of his/her games |
|                      | <b>3</b> Owner can click one of his/her game for more details |
| <b>Exceptions</b>    |  - Error on getting information from server |
| <b>Test Class</b>    | ViewGameListTest |


| </u>Use Case 1.3</u> |      |
| -------------------- | ---- |
| <b>Name</b>          | ViewGame   |
| <b>User Stories</b>  | US 01.03.01 |
| <b>Actors</b>        | Owner |
| <b>Goal</b>          | to show a view of full report of his/her specified game |
| <b>Trigger</b>       | Owner wants to see more information about a particular game in a game list|
| <b>Precondition</b>  | the game is in owner's inventory |
| <b>Postcondition</b> | On success, the owner can see a view of his/her game |
| <b>BasicFlow</b>     | <b>1</b> Owner chooess one game of his/her game list |
|                      | <b>2</b> System shows all information of the chosen game |
|                      | <b>3</b> Owner can click 'edit' to modify game's information |
|                      | <b>4</b> Owner can click 'delete' to remove|
|                      | <b>4</b> Owner can click 'Done' to exit, back to game list |
| <b>Exceptions</b>    | - Error on getting information from server |
| <b>Test Class</b>    | ViewGameListTest  |

| </u>Use Case 1.4</u> |      |
| -------------------- | ---- |
| <b>Name</b>          | EditGame   |
| <b>User Stories</b>  | US 01.04.01 |
| <b>Actors</b>        | Owner |
| <b>Goal</b>          | Modify a game's information in owner's inventory, such as name,price per day, ect  |
| <b>Trigger</b>       | Owner wants change information about a particular game in his inventory|
| <b>Precondition</b>  | The game is in owner's inventory and server|
| <b>Postcondition</b> | On success, the game's information has been updated to server.|
|                      | The owner can see an updated game in his inventory|
| <b>BasicFlow</b>     | <b>1</b> Owner navigates to viewGame screen, clicks edit option |
|                      | <b>2</b> System returns specified game description page. |
|                      | <b>3</b> Owner inputs new information,and click save  |
|                      | <b>4</b> system confirms and updates the value to server |
| <b>Exceptions</b>    | - Error on loading/savng information from server |
|                      | - invalid inputs  |
| <b>Test Class</b>    | EditGameTest  |

| </u>Use Case 1.5</u> |      |
| -------------------- | ---- |
| <b>Name</b>          | DeleteGame   |
| <b>User Stories</b>  | US 01.05.01 |
| <b>Actors</b>        | Owner |
| <b>Goal</b>          | delete a game in owner's inventory |
| <b>Trigger</b>       | Owner wants delete a game from his/her inventory|
| <b>Precondition</b>  | The game is in owner's inventory and server|
| <b>Postcondition</b> | On success, the game is delete from server.|
|                      | the game is removed from owner's inventory|
| <b>BasicFlow</b>     | <b>1</b> Owner navigates to viewGame screen, clicks delete option |
|                      | <b>2</b> System need to confirms if the owner wants to delete or not |
|                      | <b>3</b> Owner confirms  |
|                      | <b>4</b> system deletes the game from server and inventory |
| <b>Exceptions</b>    | - Error on loading/savng information from server |
|                      | - the game is renting  |
|                      | - owner selects cancel  |
| <b>Test Class</b>    | DeleteGameTest  |
# User Profile
| </u>Use Case 3.1</u> |      |
| -------------------- | ---- |
| <b>Name</b>          | CreatProfile   |
| <b>User Stories</b>  | US 03.01.01 |
| <b>Actors</b>        | User |
| <b>Goal</b>          | Create an unique username with contact information |
| <b>Trigger</b>       | User chooses Register in mainpage|
| <b>Precondition</b>  | The User does not register before|
| <b>Postcondition</b> | On success, the user is created, username and contact information have been added to server.|
| <b>BasicFlow</b>     | <b>1</b> User clicks Sign in option|
|                      | <b>2</b> User inputs username and contact information, then clicks register |
|                      | <b>3</b> system saves inputs to server, prompt successful  |
|                      | <b>4</b> system redirect user to main page |
| <b>Exceptions</b>    | - Error on loading/savng information from server |
|                      | - the username has been taken  |
|                      | - invalid contact information  |
| <b>Test Class</b>    | ProfileTest |

| </u>Use Case 3.2</u> |      |
| -------------------- | ---- |
| <b>Name</b>          | EditProfile   |
| <b>User Stories</b>  | US 03.02.01 |
| <b>Actors</b>        | User |
| <b>Goal</b>          | Allow user to modify his/her contact information |
| <b>Trigger</b>       | User chooses Edit profile in setting|
| <b>Precondition</b>  | User has been successfully created|
| <b>Postcondition</b> | On success, the user's profile is edited, contact information have been updated to server and setting.|
| <b>BasicFlow</b>     | <b>1</b> User clicks Edit profile option in setting page|
|                      | <b>2</b> User inputs new contact information, then clicks save or cancel |
|                      | <b>3</b> system confirms and saves inputs to server, prompt successful (or something goes wrong) |
|                      | <b>4</b> system redirect user to setting page |
| <b>Exceptions</b>    | - Error on loading/savng information from server |
|                      | - invalid contact information  |
|                      | - users clicks cancel  |
| <b>Test Class</b>    | ProfileTest |

| </u>Use Case 3.3</u> |      |
| -------------------- | ---- |
| <b>Name</b>          | ShowContact |
| <b>User Stories</b>  | US 03.03.01 |
| <b>Actors</b>        | User |
| <b>Goal</b>          | when a username is presented for a thing, show its contact information. |
| <b>Trigger</b>       | User clicks on a username|
| <b>Precondition</b>  | User has been successfully created|
| <b>Postcondition</b> | On success, the user is able to use its contact information|
| <b>BasicFlow</b>     | <b>1</b> User clicks on a username|
|                      | <b>2</b> system shows its contact information |
|                      | <b>3</b> the User will be back to previous page if he/she clicks Done  |
| <b>Exceptions</b>    | - Error on loading/savng information from server |
| <b>Test Class</b>    | ProfileTest |
https://github.com/CMPUT301W16T15/Shareo/blob/master/src/app/src/androidTest/java/cmput301w16t15/shareo/ProfileTest.java

# Searching
| </u>Use Case 4.1</u> |      |
| -------------------- | ---- |
| <b>Name</b>          | searchForUnborrowedGames |
| <b>User Stories</b>  | US 04.01 |
|                      | US 04.02 |
|                      |
| <b>Actors</b>        | Borrower |
| <b>Goal</b>          | Borrower gets a list of unborrowed games. |
| <b>Trigger</b>       | Borrower selects the search for games option |
| <b>Precondition</b>  | Borrower has authenticated successfully to the server |
| <b>Postcondition</b> | Borrower sees a list of unborrowed games |
| <b>BasicFlow</b>     | <b>1</b> Borrower selects the search for games option |
|                      | <b>2</b> System gets data from the server. |
|                      | <b>3</b> System re-directs borrower to a search menu  |
|                      | <b>4</b> Borrower selects the view unborrowed games option |
|                      | <b>5</b> Borrower may optionally additionally filter by
|                      | Game name, game keywords, game type |
|                      | <b>6</b> Borrower select the search option. |
|                      | <b>7</b> System will retrieve filtered data |
|                      | <b>8</b> Borrower can view all games unborrowed along with their name, description, game  
|                      | type, owner username, number of players, and game status |
| <b>Exceptions</b>    | <b>1</b> If borrower is not currently connected to the internet, |
|                      | <b>1.1</b> Retrieve corresponding game data from borrower's local filesystem. |
|                      | <b>1.2</b> Go to step 3 |
|                      | <b>6</b> If the borrower fails to select the view unborrowed games option or fails to filter  |                      | by additional criteria (such as view my games which have been bidded on), |
|                      | <b>6.1</b> System displays error message saying Invalid Search |
|                      | <b>6.2</b> If borrower is now successful, go to step 7. |
|                      | <b>7</b> If borrower has no search results, |
|                      | <b>7.1</b> Display error message pertaining to no search results found. |
| <b>Test Class</b>    | SearchTest |
|                      |
| </u>Use Case 4.2</u> |      |
| -------------------- | ---- |
| <b>Name</b>          | searchForBiddedGames |
| <b>User Stories</b>  | US 04.03 |
|                      |
| <b>Actors</b>        | Owner |
| <b>Goal</b>          | Owner gets a list of his/her games that have been bidded on|
| <b>Trigger</b>       | Owner selects the search for games option |
| <b>Precondition</b>  | Owner has authenticated successfully to the server |
| <b>Postcondition</b> | Owner sees a list of his/her games that have been bidded on |
| <b>BasicFlow</b>     | <b>1</b> Owner selects the search for games option |
|                      | <b>2</b> System gets data from the server. |
|                      | <b>3</b> System re-directs owner to a search menu  |
|                      | <b>4</b> Owner selects the view games that I own which have been bidded on option |
|                      | <b>5</b> Owner may optionally additionally filter by
|                      | Game name, game keywords, game type |
|                      | <b>6</b> Owner select the search option. |
|                      | <b>7</b> System will retrieve filtered data |
|                      | <b>8</b> Owner can view all owned games bidded on along with their name, description, game  
|                      | type, owner username, number of players, and game status |
| <b>Exceptions</b>    | <b>1</b> If owner is not currently connected to the internet, |
|                      | <b>1.1</b> Retrieve corresponding game data from borrower's local filesystem. |
|                      | <b>1.2</b> Go to step 3 |
|                      | <b>6</b> If the owner fails to select the view bidded games option or fails to filter                      |                      | by additional criteria(such as view games unborrowed games),
|                      | <b>6.1</b> System displays error message that the owner must select valid search criteria. |
|                      | <b>6.2</b> If owner is now successful, go to step 7. |
|                      | <b>7</b> If owner has no search results, |
|                      | <b>7.1</b> Display error message pertaining to no search results found. |
| <b>Test Class</b>    | SearchTest |
https://github.com/CMPUT301W16T15/Shareo/blob/master/src/app/src/androidTest/java/cmput301w16t15/shareo/SearchTest.java

# Bidding

| <u>Use Case 5.1</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | BidOnThing |
| <b>User Stories</b>  | 05.01.01 |
| <b>Actors</b>        | Borrower |
| <b>Goal</b>          | Notify the owner of the borrower's interest in an item, by placing a $/hr bid. |
| <b>Trigger</b>       | User selects a thing to bid on. |
| <b>Precondition</b>  | User wishes to borrow a thing. |
| <b>Postcondition</b> | The user's bid is submitted to the owner of the thing. |
| <b>BasicFlow</b>     | <b>1</b> User clicks the search option from the menu. |
|                      | <b>2</b> User enters in information about the thing to be searched on. |
|                      | <b>3</b> Systems displays search information about things available to be bidded on.
|                      | <b>4</b> User clicks the thing to be bidded on to bring up a dialog |
|                      | <b>5</b> User enters in a bid amount in $/hour. |
|                      | <b>6</b> User clicks the bid button. |
|                      | <b>5</b> Update thing's status to bidded. |
| <b>Exceptions</b>    | <b>2</b> Bid is too large |
|                      | <b>2.1</b> System informs user of error. |
| <b>Test Class</b>    | ModelTest, some in BiddingTest |

| <u>Use Case 5.2</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | ViewUserBids |
| <b>User Stories</b>  | 05.02.01 |
| <b>Actors</b>        | Borrower |
| <b>Goal</b>          | View a list of all items bid upon. |
| <b>Trigger</b>       | User selects the bids tab. |
| <b>Precondition</b>  | User wants to review currently placed bids, that have not been declined. |
| <b>Postcondition</b> | User can review their bids. |
| <b>BasicFlow</b>     | <b>1</b> User selects the bids option from the menu. |
|                      | <b>2</b> System displays a tabbed menu consisting of lists of offers and bids |
|                      | <b>3</b> User selects the bids tab|
|                      | <b>4</b> System displays a list of things they have bidded on, the description of the thing and the thing's owner.
|                      |
|                      | <b>5</b> User selects any thing from the list, to see more detailed information about the thing bidded on. |
| <b>Test Class</b>    | ModelTest, BidsUITest, some in BiddingTest  |

| <u>Use Case 5.3</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | ViewMyThingBids |
| <b>User Stories</b>  | 05.03.01, 05.04.01, 05.05.01 |
| <b>Actors</b>        | Owner |
| <b>Goal</b>          | View a list of all items that others have bid on. |
| <b>Trigger</b>       | Owner selects the bids option from the menu. |
| <b>Precondition</b>  | Owner wants to review bids placed by other users on their things. |
| <b>Postcondition</b> | Owner is notified of new bids, and can view their bids. |
| <b>BasicFlow</b>     | <b>1</b> Owner selects the offers tab to see their things with bids. |
|                      | <b>2</b> System displays a list of all things with offers. |
|                      | <b>4</b> Owner selects an offer. |
|                      | <b>5</b> System displays information about the item including the bid amount and current top bid amount. |
| <b>Test Class</b>    | ModelTest, OffersUITest, some in BiddingTest |

| <u>Use Case 5.4</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | AcceptOrDeclineBids |
| <b>User Stories</b>  | 05.06.01 |
| <b>Actors</b>        | Owner |
| <b>Goal</b>          | Accept a bid for one borrower, or refuse a borrower's bid. |
| <b>Trigger</b>       | Owner selects the bids option. |
| <b>Precondition</b>  | Owner is currently successfully authenticated to the server.|
| <b>Postcondition</b> | Status of games change if accepted and get removed from bids if declined |
| <b>BasicFlow</b>     | <b>1</b> Owner selects bids option. |
|                      | <b>2</b> System displays information include a layout of tabs with Offers and Bids. |
|                      | <b>3</b> Owner selects a specific offer from the offers tab. |
|                      | <b>4</b> Owner hits accept offer or decline bid button. |
|                      |   <b>4.1</b> Owner accepts bid. |
|                      |   <b>4.1a</b> Owner can select a meeting place for the game to be picked up|
|                      |   <b>4.1b</> User will be notified of the meeting place by clicking on a new game with
|                      |   the borrowed tab.
|                      |     <b>4.1.1</b> All bids other than the accepted bid are declined. |
|                      |     <b>4.1.2</b> Users who had their bids have their bids removed from bids tab. |
|                      |     <b>4.1.3</b> User with accepted bid is notified . |
|                      |     <b>4.1.4</b> Thing changes status to borrowed. |
|                      |     <b>4.1.5</b> Thing removes all bids on it. |
|                      |   <b>4.2</b> Owner declines bid. |
|                      |     <b>4.2.1</b> User whose bid is declined is removed from the bids tab.|
|                      |     <b>4.2.2</b> Thing removes bid. |
|                      | <b>5</b> Offer is removed from Owner's offer tab. |
| <b>Test Class</b>    | ModelTest, OffersUITest, some in BiddingTest |

https://github.com/CMPUT301W16T15/Shareo/blob/master/src/app/src/androidTest/java/cmput301w16t15/shareo/BiddingTest.java

# Borrowing
| <u>Use Case 6.1</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | viewBorrowedList |
| <b>User Stories</b>  | 06.01.01 |
| <b>Actors</b>        | Borrower |
| <b>Goal</b>          | Borrower can view a list of games that they are currently borrowing from others. |
| <b>Trigger</b>       | Borrower clicks the borrowing option |
| <b>Precondition</b>  | Borrower is currently successfully authenticated to the server. |
| <b>Postcondition</b> | On success, the borrowed game(s) will be displayed. |
| <b>BasicFlow</b>     | <b>1</b> Borrower logs into the server. |
|                      | <b>2</b> System requests corresponding data from the server.
|                      | <b>3</b> System re-directs owner to a tabbed menu containing Available, Borrowing, Lending.
|                      | <b>4</b> Borrower clicks the borrowing tab. |
|                      | <b>5</b> System displays list of borrowed games with their game names, game descriptions, and the username of the game owner. |
| <b>Exceptions</b>    | <b>2</b>  Borrower is not connected to the server. |
|                      | <b>2.1</b> System will request borrowed game data from borrower's local filesystem. |
|                      | <b>2.2</b> Go to step 3 |
|                      | <b>4</b> If the borrower has no games that they are currently borrowing, |
|                      | <b>4.1</b> No borrowed games will be displayed. |
| <b>Test Class</b>    | BorrowingUITest |
|                      |
| <u>Use Case 6.2</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | viewMyGamesBorrowedList |
| <b>User Stories</b>  | 06.01.02 |
| <b>Actors</b>        | Owner |
| <b>Goal</b>          | Owner can view a list of games that they own which are currently being borrowed by others. |
| <b>Trigger</b>       | Owner clicks the Lending tab. |
| <b>Precondition</b>  | Owner is currently successfully authenticated to the server. |
| <b>Postcondition</b> | On success, the owner's games which are currently being borrowed by others will be displayed. |
| <b>BasicFlow</b>     | <b>1</b> Owner logs in to server. |
|                      | <b>2</b> System requests corresponding data from the server.
|                      | <b>3</b> System re-directs owner to a tabbed menu containing Available, Borrowing, Lending. 
|                      | <b>4</b> Owner clicks the option to view games that are currently being borrowed. |
|                      | <b>5>/b> System redirects owner to a page containing a list of games currently
|                      | being borrowed. |
| <b>Exceptions</b>    | <b>1</b> Owner is not currently connected to the server |
|                      | <b>1.1a</b> System will request the data from the owner's local file system.|
|                      | <b>5</b> Owner currently has no games that are currently being borrowed by others |
|                      | <b>5.1</b> No games will be displayed.. |
| <b>Test Class</b>    | LendingUITest  |

https://github.com/CMPUT301W16T15/Shareo/blob/master/src/app/src/androidTest/java/cmput301w16t15/shareo/BorrowingTest.java
# Returning 
| <u>Use Case 7.1</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | returnToAvailable |
| <b>User Stories</b>  | 07.01.01 |
|                      |
| <b>Primary Actor</b> | Owner |
| <b>Goal</b>          | Owner can set a returned game to available. |
| <b>Trigger</b>       | Owner selects the Lending Tab |
| <b>Precondition</b>  | Owner has authenticated successfully with the server. |
| <b>Postcondition</b> | On success, the returned game(s) status is changed to available. |
| <b>Basic Flow</b>    | <b>1</b> Owner clicks the lending tab. |
|                      | <b>2</b> System requests corresponding data from the server. |
|                      | <b>3</b> System re-directs owner to lent games list. |
|                      | <b>4</b>. System displays the list of lent game(s) after contacting server
|                      | <b>5</b> Owner selects the lent game from the list. |
|                      | <b>6</b> Owner clicks the return game option.|
|                      | <b>7</b> System changes the status of the returned game(s) from Lent to Available. |
|                      | <b>7.1</b> The available game will now appear in the user's available tab. |
| <b>Exceptions</b>    | <b>2a</b> If the owner has no games whose status is listed as lent to others, |
|                      | <b>2.1a</b> No lent games will be displayed. |
|                      |
|                      | <b>2b</b> :If the server cannot be contacted, then : |
|                      | <b>2.1b</b> System will request owner's returned games from owner's local filesystem. |
|                      | <b>2.2b</b> Go to step 3                      
|                      | <b>6b</b> If the owner is not connected to the internet after returning a game |                      |  
|                      | <b>6.1b</b> The system will save the changes to the owner's local filesystem instead. |
| <b>Test Class</b>    |

https://github.com/CMPUT301W16T15/Shareo/blob/master/src/app/src/androidTest/java/cmput301w16t15/shareo/ReturningTest.java

# Offline Behavior
See Usecase 1.1

#Pictures

| </u>Use Case 9.1</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | AddPicture |
| <b>User Stories</b>  | 09.01.01<br>09.03.01<br>09.04.01 |
| <b>Actors</b>        | Owner<br>Sysadmin |
| <b>Goal</b>          | Add a photo to a game |
| <b>Trigger</b>       | Owner clicks add button |
| <b>Precondition</b>  | Owner is creating or editing game |
| <b>Postcondition</b> | Anyone who can view the game can see the picture |
| <b>BasicFlow</b>     | <b>1</b> Owner chooses game they want a picture on |
|                      | <b>2</b> Owner chooses photo from photo gallery |
|                      | <b>3</b> Picture is shrunk to be 65536 Bytes |
|                      | <b>4</b> Owner confirms choice in picture |
| <b>Exceptions</b>    | <b>2</b> Picture doesn't fit in app memory, then |
|                      | <b>2.1</b> notify user to choose a smaller photo |
| <b>Test Class</b>    | PhotoTest |

| </u>Use Case 9.2</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | Delete Picture |
| <b>User Stories</b>  | 09.02.01 |
| <b>Actors</b>        | Owner |
| <b>Goal</b>          | Delete a photo from a game |
| <b>Trigger</b>       | Owner clicks delete button |
| <b>Precondition</b>  | Owner is editing game |
| <b>Postcondition</b> | Anyone who can view the game can no longer see picture |
| <b>BasicFlow</b>     | <b>1</b> Owner chooses game they want to remove a photo from |
|                      | <b>2</b> Owner clicks delete button |
|                      | <b>4</b> Owner confirms change |
| <b>Test Class</b>    | PhotoTest |

#Geolocation

| </u>Use Case 10.1</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | ChoosePickupLocation |
| <b>User Stories</b>  | 10.01.01<br>09.02.01 |
| <b>Actors</b>        | Owner<br>Borrower |
| <b>Goal</b>          | Choose a pickup spot for borrowed game |
| <b>Trigger</b>       | Owner accepts bid |
| <b>Precondition</b>  | Owner wants to lend game out |
| <b>Postcondition</b> | Borrower is notified of place to pick up game |
| <b>BasicFlow</b>     | <b>1</b> Owner accepts a bid |
|                      | <b>2</b> Owner chooses a location on a map |
|                      | <b>3</b> Borrower is notified of bid acceptance |
|                      | <b>4</b> Borrower can check map for where to pick it up |
| <b>Test Class</b>    | GeolocationTest |

#Extra

| </u>Use Case 11.1</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | SearchByOtherFields |
| <b>User Stories</b>  | 11.01.01 |
| <b>Actors</b>        | User |
| <b>Goal</b>          | Search by other fields in a game |
| <b>Trigger</b>       | User clicks search tab |
| <b>Precondition</b>  | User wants to search for games |
| <b>Postcondition</b> | User able to search under specified field |
| <b>BasicFlow</b>     | <b>1</b> User clicks search tab |
|                      | <b>2</b> User selects what field they want to search by |
|                      | <b>3</b> User types what information they want to be found |
|                      | <b>4</b> List of games matching information is returned |
| <b>Test Class</b>    | ModelTest |

| </u>Use Case 11.2</u>  |      |
| -------------------- | ---- |
| <b>Name</b>          | FuzzySearch |
| <b>User Stories</b>  | 11.02.01 |
| <b>Actors</b>        | User |
| <b>Goal</b>          | Search close to what information is typed in |
| <b>Trigger</b>       | User clicks search tab |
| <b>Precondition</b>  | User wants to search for games |
| <b>Postcondition</b> | User finds results close to what they searched for |
| <b>BasicFlow</b>     | <b>1</b> User clicks search tab |
|                      | <b>2</b> User selects what field they want to search by |
|                      | <b>3</b> User types what information they want to be found |
|                      | <b>4</b> List of games closely matching information is returned |
| <b>Test Class</b>    | ModelTest |