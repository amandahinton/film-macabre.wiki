# Routes that return an HTML page that the user can interact with

All pages will have navigation bar with login/signup or logout buttons

## /login
* This page displays a log in form
    * GET /login
    * POST /login

## /register
* This page displays a register form.
    * GET /register
    * POST /register

## /
* This page displays three featured shelves and hero image with application introduction. Logged in users have a button to go to their profile page.  Logged out users have a register button.
    * GET /

## /shelves/new
* This page displays a form with which a logged in user can craft a new shelf.
    * GET /shelves/new
    * POST /shelves

## /shelves/:id
* This page displays all the movies in the user's shelf. If the logged in user owns the shelf, this page also displays an edit and delete button.
    * GET /shelves/:id
    * PUT /shelves/:id
    * DELETE /shelves/:id

## /movies
* This page displays all of the movies in our database ordered by various options (aggregate rating, most recently added, year released, alphabetical).  Users can also filter by tag, director, etc...
    * GET /movies

## /movies/:id
* This page displays all of the available details of the movie including aggregate rating and truncated reviews.
    * GET /movies/:id

## /movies/new (suggestion)
* This page displays a form for users to suggest new movies to be added to the application.
    * GET /movies/new
    * POST /movies/new

## /reviews/:id
* This page displays one review in total.
    * GET /reviews/:id
    * PUT /reviews/:id
    * DELETE /reviews/:id

## /reviews/new
* This page displays a form for users to submit a review.
    * GET /reviews/new
    * POST /reviews/new

## /users/:id
* This is their profile page, which includes the user's shelves and a list of their reviews.
    * GET users/:id