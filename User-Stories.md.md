Welcome to the QuoraHistoryCloneProject wiki!
# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can read answers to questions I am interested in without having to enter credentials. 

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxQuestions.
      * So that I can easily log out to keep my information secure.

## FauxQuestions

### Create FauxQuestions

* As a logged in user, I want to be able to post new FauxQuestion.
  * When I'm on the `/new-question` page:
    * I can write and submit a new FauxQuestion.
      * So that I can ask a question.

### Viewing FauxQuestion

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent FauxQuestions.
  * When I'm on the `/fauxquestion` page:
    * I can view the ten most recently posted FauxQuestions.
      * So that I can read the answers other users have posted.

* As a logged in _or_ logged out user, I want to be able to view a specific FauxQuestion and its associated FauxAnswers and FauxUpVotes.
  * When I'm on the `/fauxquestion/:id` page:
    * I can view the content of the FauxQuestion, as well as the associated FauxAnswers and FauxUpVotes.
      * So that I can read and interact with FauxAnswers.

### Editing FauxQuestions

* As a logged in user, I want to be able to edit my FauxTweets by clicking an Edit button associated with the FauxTweet anywhere that FauxTweet appears.
  * When I'm on the `/fauxtweets`, `/fauxtweets/:id`, or `/users/:id/fauxtweets` pages:
    * I can click "Edit" to make permanent changes to FauxQuestions I have posted. (.edited)
      * So that I can fix any errors I make in my FauxQuestions.

### Deleting FauxQuestions and FauxQuestions

* As a logged in user, I want to be able to delete my FauxQuestions by clicking a Delete button associated with the FauxQuestion anywhere that FauxQuestion appears.
  * When I'm on the `/fauxquestions`, `/fauxquestions/:id`, or `/users/:id/fauxquestions` pages:
    * I can click "Delete" to permanently delete a FauxQuestion I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.