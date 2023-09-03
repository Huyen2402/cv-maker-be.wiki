## Frontend (FE):
Save accessToken and refreshToken in localstorage.
Create a base API service that other API services will reuse. Each time an API call to the Backend (BE) is made, check if the access token is still valid. If it has expired, make a call to the refreshToken API.
If the refreshToken API returns a status code 200, store the new accessToken and refreshToken in localstorage. If it returns a status code 403, redirect to the /login page.

***

## Backend (BE):
Implement an authentication middleware.
The refreshToken API accepts the refreshToken from the request body.
Check if the refreshToken exists in the user_login table. If it doesn't exist, return a status code 403. If it has already been used, delete all record in the user_login table with condition user_login.userId = userId (from refreshToken).
The API should then return a new accessToken and refreshToken.

***

## Database (DB):
Modify the user_login table by removing the accessToken column, and only use the refreshToken column.