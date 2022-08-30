### Sign up

* As a new user I will be unregistered and unauthorized, I want to be able to sign up for an account via a sign up form 
  * I would like to sign up for an account by entering my username, email, and password.
  * I would like for the website to log me in immediately after successfully signing up for a new account
    * I should be able to have full access to the site after registering

### Log in
* After logging in, I would like to be redirected to the home page where I can view all events posted on Event Fright
  * If I enter invalid data or present a password that does not meet the minimum length requirements, I would like to be informed of these errors and granted another opportunity to sign up with valid credentials
* As a registered user, I would like to be able to log into my account by providing my username or email and password
* As a logged in user, I would like to be able to view all event posts by other users, view my own event post, edit/update my event(s), create a new event, or delete an event(s) if I chose to

### Log out
* As a logged in user, I should be able to log out of my account via an easy to find logout button
  * While on any page of the app I should able to:
    * Log out of my account and be redirected to the login page

## FauxEvents
### Create and Post FauxEvents
* As a logged in user, I should be able to create and post my own event(s)
  * When I'm on the `/events` page:
    * I can create a new event by providing the event's title, venue, time/date, and a brief description of the event
    * I would like to be notified if the venue that I'm holding my event at is conflicting with someone else's event via date/time checks
* Once my event is created I would like to see my event on the homepage feed

### Edit FauxEvents
* As a logged in user, I should be able to edit/update my own event(s)
  * When I'm on the `/events/:id` page:
    * I can edit my event by changing the title
    * I can edit my event by changing the description
    * I can edit my event by changing the venue
    * I can edit my event by changing the date and time

### Delete FauxEvents
* As a logged in user, I should be able to delete my own event(s)
  * When I'm on the `/events/:id` page:
    * I can delete my event

### Categories
* As a logged in user, I would like to be able to select from a list of categories to label my event
* As a logged in user, I would like to create, update, and delete a custom category

### Tickets/Registration
* As a logged in user, I would like to be able to purchase tickets to an event that another user is hosting
* As a logged in user, I would like to be able to delete my registration for an event

### Bookmark/Like events
* As a logged in user, I would like to be able to like an event
* As a logged in user, I would like to be able to remove a like from an event
