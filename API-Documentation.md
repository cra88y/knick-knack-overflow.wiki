API routes that return JSON and that will be used by the frontend routes for accessing the database from the backend


## Answers
  * A logged in user may create a new answer to an existing question without causing a refresh/redirect.
    * `POST /api/questions/:id/answers`
  * A logged in user may delete their existing answer.
    * `DELETE /api/answers/:id`
  * A logged in user may edit their existing answer.
    * `PUT /api/answers/:id`
  * A logged in or logged out user may see a specific answer.
     * `GET /api/answers/:id`
  * A logged in or logged out user user may see all the answers to a specific question.
     * `GET /api/questions/:id/answers`
