### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up through a page form.
* When I'm on the ```/signup``` page:
  * I would like to be able to enter an email, username, and password on a clearly organized form.
  * I would like the website to log me in after completing the sign-up form in order to immediately access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to display a list of the validations I failed to meet, and then repopulate the form with the valid entries 
(excluding password) so that I may retry without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the ```/login``` page:
  * I would like to be able to enter my email and password on a clearly organized form.
  * I would like the website to log me in after completing the sign-in form in order to immediately access the site's functionality.
  * When I enter invalid data on the log-up form:
    * I would like the website to display a list of the validations I failed to meet, and then repopulate the form with the valid entries (excluding password) so that I may retry without needing to refill forms I entered valid data into.

### **Demo User**
 * As an unregistered and unauthorized user, I would like an easily accessible and clear button on both the /signup and /login pages to 
   allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the /signup or /login pages:
    * I can click on a Guest User button to log me in and allow me access as a logged in user.
      * I'll be able to test the site's features and functionality without needing to stop and enter credentials.

### Log Out 
* As a logged in user, I want to easily log out with a LogOut button on the navigation bar
* While on any page of the site:
 * I can log out of my account and be redirected to the home page showing recently asked questions.
   * So that I can easily log out to keep my information secure.

### View Questions
- As a logged in or logged out user, I want to be able to view a selection of the most recent questions.
  - When I'm on the /questions page:
    - I can view the ten most recently posted questions.
      - So that I can read and interact with the questions of my fellow knick-knackers.

### Create Questions
- As a logged in user, I want to be able to create new questions.
  * When I'm on the /new-questions page:
    * I can write and submit a new question.
      * So that ask the community about my knick-knacks.

### Update A Question
- Given I am a LOGGED IN user, and I want to be able to edit any of the questions that I posted
by going to the page associated with that question, by clicking an edit button.
    - When I'm on ```/questions/:id``` page...
        - Then I can chose to edit the question on that page owned by ME...
            - So that I can clarify or change any part of my question.

### Delete a Question
- Given I am a LOGGED IN user, and I want to be able to delete any of the questions I have myself written by navigating the that questions page, and clicking a delete button.
    - When I am on ```/questions/:id``` page...
        - Then I can chose to click a delete button (provided that question is owned by me)...
            - Which well then pop up a confirm model...
                - So I may remove a question from the website I no longer wish people can see.

### View Answers
- As a logged in or logged out user, I want to be able to view answers associated with question I'm viewing.
  - When I'm on the ```/questions/:id``` page:
    - I can view the answers to the question of the page I'm currently on so that I can read and interact with the answersof my fellow knick-knackers.

### Create an Answer
- As a logged in user, I want to be able to create new answer to a question.
  * When I'm on the ```/questions/:id/answers``` page:
    * I can write and submit a new answer to a question.
      * So that answer community questions about knick knacks.

### Update an Answer
- Given I am a LOGGED IN user, and I want to be able to edit any of the answers that I posted
by going to the page associated with that answer, by clicking an edit button.
    - When I'm on ```/questions/:id/answers``` page...
        - Then I can chose to edit the answer on that page owned by ME...
            - So that I can clarify or change any part of my question.

### Delete an Answer
- Given I am a LOGGED IN user, and I want to be able to delete any of the answers I have myself written by navigating the that answer's page, and clicking a delete button.
    - When I am on ```/questions/:id/answers``` page...
        - Then I can chose to click a delete button (provided that answer is owned by me)...
            - Which well then pop up a confirm model...
                - So I may remove an answer from the website I no longer wish people can see.

### Upvote an Answer
- As a logged in user, I want to be able to upvote an answer to a question.
  * When I'm on the ```/answers/:id/votes``` page:
    * I can upvote an answer.
      * So that I can upvote good answers regarding knick knacks.

### Revoke an Upvote of an Answer
- As a logged in user, I want to be able to revoke my upvote of an answer to a question.
  * When I'm on the ```/answers/:id/votes``` page:
    * I can revoke my upvote of an answer.
      * So that I can upvote good answers regarding knick knacks.

### Downvote an Answer
- As a logged in user, I want to be able to downvote an answer to a question.
  * When I'm on the ```/answers/:id/votes``` page:
    * I can downvote an answer.
      * So that I can downvote bad answers regarding knick knacks.

### Revoke a Downvote to an Answer
- As a logged in user, I want to be able to revoke my downvote of an answer to a question.
  * When I'm on the ```/answers/:id/votes``` page:
    * I can revoke my downvote of an answer.
      * So that I change my mind about bad answers regarding knick knacks.

### Search
- As a logged in user, I want search by question.
  * When I'm on the ```/questions``` page:
    * I can type in a search bar and click a search button to find a question by title or content.
      * So that I can find specific questions.


TODO: VOTES, ANSWERS, AND SEARCH