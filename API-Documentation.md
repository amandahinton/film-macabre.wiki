# API routes that return JSON and that will be used by the frontend routes for accessing the database from the backend

## API-Routes
This web app uses the following API routes to dynamically update the page for specific features.

## Movie Reviews
* A logged in user may delete one of their own Reviews, removing it from the list of visible Reviews without causing a refresh/redirect.
    * DELETE /api/reviews/:id