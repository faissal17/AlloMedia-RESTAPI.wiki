# Structure

project-root
|-- node_modules
|-- public
|-- src
|   |-- controller
|   |   |-- client
|   |   |   |-- clientController.js
|   |   |-- activeEmailController.js
|   |   |-- authController.js
|   |   |-- forgetPasswordController.js
|   |   |-- ResetPasswordController.js
|   |-- database
|   |   |-- connection.js
|   |-- helpers
|   |   |-- hashPassword.js
|   |-- middlewares
|   |   |-- authMiddleware.js
|   |   |-- clientMiddleware.js
|   |-- models
|   |   |-- User.js
|   |   |-- Role.js
|   |-- routes
|   |   |-- client
|   |   |   |-- clientRoute.js
|   |   |-- livreur
|   |   |   |-- livreurRoute.js
|   |   |-- manager
|   |   |   |-- managerRoute.js
|   |   |-- auth.js
|   |   |-- forgetPassword.js
|   |   |-- ResetPassword.js
|   |-- utils
|   |   |-- SendEmail.js
|   |   |-- sendActivateEmail.js
|-- test
|   |-- forgetPassword.test.js
|   |-- login.test.js
|   |-- register.test.js
|   |-- resetPassword.test.js
|-- .dockerignore
|-- .env
|-- .env-example
|-- .gitignore
|-- app.js
|-- Dockerfile
|-- package-lock.json
|-- package.json
|-- README.md
