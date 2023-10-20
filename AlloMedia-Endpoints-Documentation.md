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
### Forget password
* Endpoint: /api/auth/forgetpassword
* Method: POST
* Description: Allow the user to receive an email to return his password
* Request Body: 
    > email(string): the email is required to send an email <br>
* Response:
    > Successful operation: message: please check your email <br>
    > forget password failure: email does not exist or something went wrong <br>
### Reset Password
* Endpoint: /api/auth/resetpassword/:token
* Method: POST
* Description: Allow the user and after clicking the link sent to his email to reset his password and update it
* Request Body: 
    > password(string): new user password <br>
* Response:
    > Successful operation: Password reset successfully <br>
    > reset password failure: token expired or internal server error <br>
 