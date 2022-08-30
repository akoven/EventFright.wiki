# Database Schema
![EventFright (1)](https://user-images.githubusercontent.com/89858837/187480398-9428d265-a5d9-4490-8486-2187f5ca7228.png)

# Backend Routes
## Users
`GET /api/users`
* Returns information for all users

`GET /api/users/:id`
* Returns user information for a specific user

## Sessions
`GET /api/auth/signup`
* Returns the information of a newly registered user

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth`
* Logs out a user

## Events 
`GET /api/events`
* Get all events

`POST /api/events`
* Post an event

`PUT /api/events/:id`
* Edits an event title, venue, location, or date/time

`DELETE /api/events/:id`
* Deletes a specific event

# Categories
`GET /api/categories`
* Get all categories

`GET /api/categories/:userId`
* Get all categories for a specific user

`POST /api/categories/:userId`
* Create a custom category

`PUT /api/categories/:userId/:id`
* Edit a custom category

`DELETE /api/categories/:userId/:id`
* Delete a custom category

# Bookmark events(aka Likes)
`GET /api/favorite-events`
* Get bookmarked events

`POST /api/favorite-events`
* Like an event

`DELETE /api/favorite-events/eventId`
* Remove an event from the "bookmark" list

# Registration
`GET /api/tickets`
* Get a list of registered events

`POST /api/tickets`
* Purchase a ticket or tickets for an event

`DELETE /api/tickets/:eventId`
* Delete registration for an event

