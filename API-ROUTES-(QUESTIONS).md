# Front End Routes

- A user that is not logged OR logged in may access a page that displays questions
    - ```GET /questions```

- A user who is logged in OR not logged in may go to a page containing a question and it's answers
    - If the user is logged they may choose to answer that question
        - If the user is logged in AND owns the question, they may decide to edit / delete that question
            - ```/questions/:questionId```

- A user that is logged in and on a page with one of their questions, may choose to edit that question
    - ```PUT /questions/:questionId```

# API Routes

- A user that is not logged OR logged in in may view questions on the site
    - ```GET /api/questions```

- A logged in user may search for specific questions containing matching content
    - ```GET /api/questions/:keywords```

- A logged in user may post his/her/their own questions available publicly
    - ```POST /api/questions```

- A logged in user may edit their own questions
    - ```PUT /api/questions/:questionId```

- A logged in user may delete his/her/their own questions
    - ```DELETE /api/questions/:questionId```


