# List of user stories for each feature and their respective acceptance criteria

## Users

### Registering
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a registration form.
    * When I'm on the ```/register``` page:
        * I would like to be able to enter my email, name, age, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
### Logging in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form accessed by a button on the navigation bar.
    * When I'm on the ```/login``` page:
        * I would like to be able to enter my username and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the login form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the login form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid username.
            * So that I can try again without needing to refill the field I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the ```/register``` and ```/login``` pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the ```/register``` or ```/login``` pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Logging Out
* As a logged in user, I want to log out via an easy-to-find logout button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to homepage.
            * So that I can easily log out to keep my information secure.
### Following Other Users
* As a logged in user, I want to follow other users

## Shelves
### Creating Shelves
* As a logged in user, I want to be able to create new shelves.
    * By default:
        * I get 3 shelves when I register (Favorites, Watched, Want-to-watch)
            * So that I can add movies to my shelves immediately.
    * When I'm on the ```/shelves/new``` page:
        * I can name and create a new shelf.
            * So that I can curate a custom playlist.
### Viewing Shelves
* As a logged in user, I want to be able to view my shelves and other users' shelves.
    * When I'm on the ```/users/:id``` page:
        * I can view all of the shelves of the user with that id.
            * So that I can read and interact with my own movie collections and browse the shelves of others.
* As a logged in user, I want to be able to view a specific shelf and all movies contained in it.
    * When I'm on the ```/shelves/:id``` page:
        * I can view the content of the shelf, as well as the name of the shelf, when it was last updated, and who created it.
            * So that I can discover new movies and keep updated on what people are watching.
* As a logged out user, I want to be able to view the featured homepage shelves.
    * When I'm on the ```/``` page:
        * I can view a small selection of curated shelves.
            * So that I can get a preview of what this site has to offer and inspire to register.
### Updating Shelves
* As a logged in user, I want to be able to edit my shelves by clicking an Edit button associated with the shelf.
    * When I'm on the ```/shelves/:id``` pages:
        * I can click "Edit" to change the names of custom shelves.
        * I can click "Edit" to delete any movies from shelves.
        * I cannot edit the three default shelf names.
            * So that I can fix any errors or update my collections.
### Deleting Shelves
* As a logged in user, I want to be able to delete my shelves by clicking a Delete button associated with the shelf.
    * When I'm on the ```/shelves/:id``` pages:
        * I cannot delete the three default shelves.
        * I can click "Delete" to remove one of my custom shelves.
            * So that I can fix any errors or update my collections.
## Movies
### Adding Movies to Shelves
* As a logged in user, I want to be able to add movies to various shelves.
    * When I'm on the ```/movies/:id``` page:
        * I can click a button to add movie to specific shelf (dropdown).
            * So that I can curate different collections.
### Viewing Movie Details
* As any user, I want to be able to view all of the content available for the movie.
    * When I'm on any page that shows the movie title/poster:
        * I can click the movie/poster to view all the details of the movie with that id.
            * So that I can learn about different movies and determine if that movie should be added to any shelf.
### Suggest Movies for Database
* As a logged in user, I want to be able to suggest movies to be added to the application.
    * When I'm on the ```/movies/new/```:
        * I can fill out the details of the movie I want to add in a form and click "Submit" to suggest the movie be added.
            * So our movie database stays current and relevant.
            * So that I can share my favorite movies with other users
## Reviews
### Creating Reviews
* As a logged in user, I want to be able to review a movie.
    * When I'm on the ```/movies/:id``` page:
        * I can click on the "Review" button to open a form to rate and review that movie.
            * So that preserve and share my opinion of that movie.
### Viewing Reviews
* As any user, I want to be able to read the reviews for any movie.
    * When I'm on the ```/movies/:id``` page:
        * I can view a list of all reviews in a shortened format.
        * I can see the movie's aggregate rating.
        * I can click a "See More" button to go to the ```reviews/:id``` page.
            * So that I can browse the different reviews and see if one is interesting.
    * When I'm on the ```/reviews/:id``` page:
        * I can view the full details of the review at that id.
            * So that I can read the entire review if I found the snippet interesting.
### Updating Reviews
* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the review. If I have already left a review on a movie, I cannot make another one ("Edit" button replaces "Add Review" button on movies page.
    * When I'm on the ```/movies/:id``` or ```/reviews/:id``` page:
        * I can click "Edit" to update the text of that review and/or my rating.
        * When I open the form to edit, it will repopulate my original review's details.
            * So that I can easily fix typos and express change of opinion of my reviews.
### Deleting Reviews
* As a logged in user, I want to be able to delete my review.
    * When I'm on the ```/reviews/:id``` page:
        * I can click "Delete" to remove my review.
        * Upon deletion, I regain the option to submit a new review.
            * So that my review is no longer visible to other users.