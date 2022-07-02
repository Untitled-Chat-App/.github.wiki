# Backend Plan

**Languages/Frameworks:**  
For the backend for this app I will be using python. The framework that will be used is FastAPI which has support for websockets.

**Database**  
Postgresql or sqlite. Either way i will use SQL to use the db

## Authentication
When users sign up for the app, They can use create a Username and Password.  
Accounts can be created either by signing in with discord or using your email.
Passwords are stored hashed in the database and when a user signs in, their input is hashed and then compared.
I will use a system where the frontend needs to first sign in which will return an access token to the website.
After getting an access token the frontent cause use that token to make requests on the users behalf to the api.
So summary steps for the frontend to get access:  
1. User signs into the page
2. website makes request to api with the signin information
3. Api checks against stored password and if sign in information is correct it will not return exception
4. Api generates a limited time access token which will be sent back to the frontend and that token will be saved for the session
5. Frontend will use that access token to authorise requests such as connecting to the websocket or http requests

## Websocket
When a user joins the all chat the frontend estabalishes a websocket connection with the api using the access token from before.  
When a user sends a message that will be sent to the API, processed, stored in the db and then brodcasted to everyone else in the chat.