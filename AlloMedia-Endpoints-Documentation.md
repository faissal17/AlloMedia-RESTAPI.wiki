# Endpoints
## User Authentication Endpoints
### Register a new user
* Endpoint: /api/auth/register
* Method: POST
* Description: Allow user to register a new account
* Request Body: 
    > name(string): user full name <br>
    > email(string): user email for registration <br>
    > password(string): user password <br>
    > role(string): The user can choose between his role first and register as client or livreur <br>
* Response:
    > Successful registration: User created successfully <br>
    > Registration failure: Validation errors or an existing user with the same email. <br>
### User Login
* Endpoint: /api/auth/login
* Method: POST
* Description: Allow user login to an existing account
* Request Body: 
     > email(string): the email is required to check if it exists to continue the login process <br>
     > password(string): User's password <br>
* Response:
    > Successful Login: login successfully <br>
    > Login failure: password or email is wrong <br>