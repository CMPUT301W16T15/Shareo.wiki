## Things

US 01.01.01

As an owner, I want to add a card game in my inventory, each denoted with a clear, suitable description.

-try entering string in price

-try adding with one blank field


US 01.02.01

As an owner, I want to view a list of all my inventory, and their descriptions and statuses.

US 01.03.01

As an owner, I want to view one of my inventory, and its description and status.

US 01.04.01

As an owner, I want to modify a card game in my inventory.

-try saving with one blank field 

-try entering string in price

US 01.05.01

As an owner, I want to delete a card game in my inventory.
-try canceling 

##Status
US 02.01.01 

As an owner or borrower, I want a thing to have a status of one of: available, bidded, or borrowed.

##User profile

US 03.01.01

As a user, I want a profile with a unique username and my contact information.

-try an empty username or contact information

-try an existing username

-try non-numeric value in contact information field

US 03.02.01

As a user, I want to modify the contact information in my profile.
-try blank field
-try non-numeric value in contact information field

US 03.03.01

As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.

##Searching

US 04.01.01 As a borrower, I want to specify a set of keywords, and search for all things not currently borrowed whose description contains all the keywords.

Note: Our **WOW factor** is search.  Search is fuzzy and can be filtered by the following fields: description, name, category or owner.

Try to test with a partial keyword.

Try to test without any keywords

Try to test with one keyword

Try to test with multiple keywords

Acceptance Criterion 1: Given that the borrower enters a keyword that matches a keyword in a game(s) that is currently unborrowed, then the corresponding game(s) will be displayed.
Acceptance Criterion 2: Given that the borrower enters a keyword that fails to match any unborrowed games, then the games not found message is displayed, and no games will be displayed to the borrower.

US 04.02.01 As a borrower, I want search results to show each thing not currently borrowed with its description, owner username, and status.

Try to test to see if a description shows up after searching for things not currently borrowed.

Try to test to see if owner's username shows up after searching for things not currently borrowed.

Try to test to see if status shows up after searching for things not currently borrowed.

Acceptance Criterion 1: Given that the borrower selects the option to search for all games currently not borrowed and there are unborrowed games available, then for each game, the description, owner username, and status of the game will be displayed.
Acceptance Criterion 2: Given that the borrower selects the option to search for all games currently not borrowed and there are no unborrowed games available, then the no search results found message will be displayed, and no games will be displayed to the borrower.

##Bidding

US 05.01.01 As a borrower, I want to bid for an available thing, with a monetary rate (in dollars per hour).

US 05.02.01 As a borrower, I want to view a list of things I have bidded on that are pending, each thing with its description, owner username, and my bid.

US 05.03.01 As an owner, I want to be notified of a bid.

US 05.04.01 As an owner, I want to view a list of my things with bids.

US 05.05.01 As an owner, I want to view the bids on one of my things.

US 05.06.01 As an owner, I want to accept a bid on one of my things, setting its status to borrowed. (Any other bids are declined.)

US 05.07.01 As an owner, I want to decline a bid on one of my things.

##Borrowing

US 06.01.01 As a borrower, I want to view a list of things I am borrowing, each thing with its description and owner username.

Try to test by viewing a list of things I am borrowing when I am not borrowing anything.

Try to test by viewing a list of things I am borrowing when I am borrowing one game.

Try to test by viewing a list of things I am borrowing when I am borrowing multiple games.

Acceptance Criterion 1: Given that the borrower is currently borrowing games, then when they attempt to view their list of games being borrowed, each borrowed game will be listed with its game description as well as the username of the game owner.
Acceptance Criterion 2: Given that the borrower is currently not borrowing any games, then when they attempt to view their list of games being borrowed, the borrowed games not found message will be displayed, and no borrowed games will be displayed to the borrower.

US 06.02.01 As an owner, I want to view a list of my things being borrowed, each thing with its description and borrower username.

Try to test by viewing a list of things I am owning when I am not owning anything.

Try to test by viewing a list of things I am owning when I am owning one game.

Try to test by viewing a list of things I am owning when I am owning multiple games.

Acceptance Criterion 1: Given that the owner has game(s) being borrowed, then when they view their list of games being borrowed, each game will be listed with its game description and the username of the borrower.
Acceptance Criterion 2: Given that the owner does not have game(s) being borrowed, then when they attempt to view their list of games being borrowed, then the borrowed games not found message is display, and no gmaes will be displayed to the owner.

##Returning

US 07.01.01 As an owner, I want to set a borrowed thing to be available when it is returned.

Try to set a non-returned borrowed game to available.

Try to set one returned game to available

Try to set multiple games to be available at the same time.


Acceptance Criterion 1: Given that the owner has selected to view returned game(s) and the owner has game(s) whose status is returned, then the owner can view a list of returned game name(s) along with their description(s) and previous borrower username(s).

Then, given that the owner has selected to change the status of the returned game(s) to available, its status will be changed from returned to available.

Acceptance Criterion 2: Given that the owner has selected to view returned game(s) and the owner has game(s) whose status is returned, then the owner can view a list of returned game(s) along with their description(s) and previous borrower username(s).

Then, given that the owner does not select to change the status of the returned game(s) to available, its status will not be changed.

Acceptance Criterion 3: Given that the owner has selected to view returned game(s) and the owner does not have game(s) whose status is returned, then the no returned games message will be displayed, and no returned game(s) will be displayed.

##Offline behavior

US 08.01.01 As an owner, I want to define new things while offline, and push the additions once I get connectivity.

Try to define new things while online, then go offline right before pushing the additions.

Try to define new things while offline, stay offline, and see if it pushes once you get activity.

Try to define new things while offline, then go online right before pushing the additions.

Acceptance Criterion 1: Given that the owner has defined new games properly while offline, then the next time a connection to the network is established, the new games will be pushed to the network.

##Photographs

US 09.01.01 (added 2016-02-29)
As an owner, I want to optionally attach a photograph to a thing of mine.

US 09.02.01 (added 2016-02-29)
As an owner, I want to delete any attached photograph for a thing of mine.

US 09.03.01 (added 2016-02-29)
As an owner or borrower, I want to view any attached photograph for a thing.

US 09.04.01 (added 2016-02-29)
As a sys admin, I want each photograph to be under 65536 bytes in size.

##Location

US 10.01.01 (added 2016-02-29)
As an owner, I want to specify a geo location on a map of where to receive a thing when I accept a bid on the thing.

US 10.02.01 (added 2016-02-29)
As a borrower, I want to view the geo location of where to receive a thing I will be borrowing.

##Extra

US 11.01.01
As a user, I want to be able to search for games by things such as username, game name, and category.

US 11.02.01
As a user, I want to be able to search for things close but not exactly matching what i mean(Typos, punctuation).