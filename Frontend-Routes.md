# Routes that return an HTML page that the user can interact with

All pages will have navigation bar with register/login and logout buttons. Logged in users will see a link to their profile in the nav.

## /register
* This page displays a registration form.
    * GET users/register
    * POST users/register

## /login
* This page displays a login form.
    * GET users/login
    * POST users/login

## /
* The homepage displays three featured shelves and hero image with application introduction. Logged in users have a button to go to their profile page. Logged out users have a register button. Additional movie discovery features may be added.
    * GET /

## /users/:id
* This page shows the user's profile page, which includes their shelves and a list of their reviews.
    * GET users/:id

## /shelves/new
* This page displays a form with which a logged in user can craft a new shelf.
    * GET /shelves/new
    * POST /shelves

## /shelves/:id
* This page displays all the movies in the user's shelf. If the logged in user owns the shelf, this page also displays an edit and delete button.
    * GET /shelves/:id (view a shelf)
    * PUT /shelves/:id (update the name of a custom shelf)
    * DELETE /shelves/:id (delete a custom shelf)
    * POST /shelves/:id/movies (add movie to shelf)
    * DELETE /shelves/:id/movies (remove movie from shelf)

## /movies
* This page displays all of the movies in the database, ordered by various options (aggregate rating, most recently added, year released, alphabetical). Users can also filter by tag, director, or other available movie data.
    * GET /movies

## /movies/new
* This page displays a form for users to suggest new movies to be added to the application.
    * GET /movies/new
    * POST /movies/new

## /movies/:id
* This page displays all of the available details of an individual movie, including aggregate rating and truncated reviews.
    * GET /movies/:id

## /movies/:id/reviews/new
* This page displays a form for users to submit a review on a specific movie.
    * GET /movies/:id/reviews/new
    * POST /movies/:id/reviews/new

## /reviews/:id
* This page displays one review in total.
    * GET /reviews/:id
    * PUT /reviews/:id
    * DELETE /reviews/:id


