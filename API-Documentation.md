# API routes that return JSON and that will be used by the frontend routes for accessing the database from the backend

## Movie Reviews
* A logged in user may delete one of their own Reviews, removing it from the list of visible Reviews without causing a refresh/redirect.
    * DELETE /api/reviews/:id

## Add Movie to Shelf
* A logged in user can add a movie to a shelf by selecting the name of their shelf from the 'Add Movie' dropdown, updating the database in the background without causing a refresh/redirect on the frontend.
    * POST /api/shelves/:id/movies

## Switch between Shelves
* A logged in user can switch which shelf is displayed by clicking a different shelf name, which updates the list of movies without causing a refresh/redirect.
    * GET /api/shelves/:id