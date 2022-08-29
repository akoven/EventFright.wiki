### Sign up and Log in

* POST '/signup' sign up a new user
* POST '/login' login as a registered user

### Events
* GET '/api/events' get all events for all users
* POST '/api/events' post a new event as a logged in user
* PUT/PATCH '/api/event/eventId' edit or update a specific event
* DELETE '/api/event/eventId' delete an event that belongs to the logged in user 

### Categories
* GET '/api/categories' get all categories(entertainment, food and drink, ghost tours, Halloween events, kid friendly events)
* POST '/api/categories' add a new category
* PUT/Patch '/api/categories/categoryId' edit a category
* DELETE '/api/categories/categoryId' delete a category

### Registration
* GET '/api/tickets' get a list of events that the user has purchased tickets for
* POST '/api/tickets' purchase a ticket(s) for an event
* DELETE '/api/tickets/eventId' cancel registration for an event

### Bookmark events/Likes
* GET '/api/favorite-events' get a list of bookmarked events
* POST '/api/favorite-events' like an event
* DELETE '/api/favorite-events/eventId' remove an event from the favorite's list


