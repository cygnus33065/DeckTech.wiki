# User-facing Routes

## `/users`

### Signup route
Displays signup form
* `POST /users`

## `/session`

### Login/logout route
Displays login form
* `POST /session`
* `GET /session`
<br>

Logout button
* `DELETE /session`

## `/`

This page will display the 10 most recently created decks as well as a search page and buttons to view your decks and create a new deck
* `GET /`
* `POST /decks/new`
* `GET /decks/user/:id`

## `/decks/new`

This page will be the interface where a user can create a new deck POST will be made when the user clicks save.

* `POST /decks/new`

## `/decks/user/:id`

This will show a list of all of the users created decks. Clicking on a deck will bring you to the deck list page.

* `GET /decks/:deck_id`

## `/decks/:deck_id`

This route will bring a user to the deck list page. User will be able to edit deck and save changes.

* `PATCH /decks/deck_id`


