# Front End Routes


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


- A user that is logged in and on a page with one of their questions, may choose to edit that question
    - ```PUT /questions/:questionId```