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