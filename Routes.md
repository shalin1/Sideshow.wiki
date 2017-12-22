## Frontend Routes
```
/ - event feed, collection feed, homepage

/events/new - create an event
/events/:eventId - event view
/events/:eventId/edit - update an event

/categories/:category_id - show event category collection

/you - current user profile (includes tickets view)
/you/saved - show bookmarked events
/you/tickets - show purchased tickets
/you/created - show created events

// want to talk with my PM re:login design before starting work over break-- if modal, probably don't need frontend URLs for login
```
## Backend Routes / API Endpoints
```
users
POST /api/users - sign up
PATCH /api/users - edit profile
DELETE /api/users

session
POST /api/session - sign in
DELETE /api/session - sign out

events
GET /api/events - event index (param filtering)
GET /api/events/:id - show event
POST /api/events - create an event
PATCH /api/events - edit an event
DELETE /api/events - delete an event

tickets
POST /api/tickets - create ticket
GET /api/tickets - ticket index
GET /api/tickets/:id - show ticket
PATCH /api/tickets/:id - edit ticket
DELETE /api/tickets/:id - delete an ticket

categories
GET /api/categories - category index
GET /api/category/:id - show category

// not clear if index method is needed since it's part of home.  no editing categories directly.
```