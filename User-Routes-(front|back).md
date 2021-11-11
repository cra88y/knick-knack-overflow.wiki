## Front-End Routes
# /login
Log in page

This page displays a log in form that will make an API request to authenticate the user then redirect.
* ```GET /login```

# /signup
Sign up page

This page displays a signup form that will send a request to the API to create the user then redirect.
* ```GET /users/signup```
* ```POST /users/signup```

# /profile
User profile page

This page displays a users profile allowing them to update their information and view their own questions.
* ```PATCH /users/profile```


## API Routes
# /login
Log in page

This route authenticates a user for further logged in requests.
* ```POST /users/login```

# /signup
Sign up page

This route creates a new user in the database and then authenticates the user.
* ```POST /users/signup```

# /profile
User profile page

This route allows a user to update their stored user account information.
* ```PATCH /users/profile```

