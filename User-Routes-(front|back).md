## Front-End Routes
# Log In Page
This page displays a log in form that will make an API request to authenticate the user then redirect.
* ```GET /users/login```

# Sign Up Page
This page displays a signup form that will send a request to the API to create the user then redirect.
* ```GET /users/signup```

# User profile Page
This page displays a users profile allowing them to update their information and view their own questions.
* ```GET /users/:id```


## API Routes

# Log In
This route authenticates a user for further logged in requests.
* ```POST /api/users/login```

# Sign Up / Create User

This route creates a new user in the database and then authenticates the user.
* ```POST /api/users/signup```


# Edit User Information
This route allows a user to update their stored user account information.
* ```PATCH /api/users/:id```

