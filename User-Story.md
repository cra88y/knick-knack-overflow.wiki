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