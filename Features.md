# MVP Features

<br>
<br>

## 1. Login and Signup


* users can signup, login and logout
* demo user login so a user can try out the site
* users cannot use certain features without logging in (create or edit decks)
* logged in users are directed to their decks page to view their created decks.
* logged out users are directed to the splash page showing recently created decks.

## 2. Hosting on Heroku


## 3. Search decks

* users can search for decks by name or commander name.
* users will see a list of results and can select a deck to view it.
* is the user is not the owner of the deck they will NOT be able to edit it.
* If the user is the owner of the deck they will have the option to edit it.

## 4. Logged in users can create a deck

* user will first select their commander
* user will then select cards to fill the deck.
* user will have a save button to save their progress.
* error checking will ensure that the deck is legal.
* legal deck must have exactly 100 cards, with only 1 copy of each card allowed with the exception basic lands ("Forest, "Plains", "Swamp", "Island", and "Mountain")
* all non-land cards must be in the commander's color identity, or colorless.
* POST will be made when the user clicks on save button.
* when a card is added or removed from a deck save button will flash briefly to remind user to save.
* decks can be saved even if there are errors, but users will be reminded that deck is not legal for the format.

## 5. Deck owner can edit their deck
* from deck page user can click on edit deck to make changes.
* user can add or remove cards. Error checking will verify that deck is still legal.
* Deck will need to be saved after edits.
* as above decks with errors can be saved but user will be reminded that the deck is not format legal.
