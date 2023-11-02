## Server-side Endpoints documentation :   
You can access SWAGGER API documentation after you clone and run the project on `http://localhost:5000/api-docs`

##  Client-side Endpoints documentation :
- `/`: landing page .
- `user/ role /dashboard`: redirect the home page (You can't access this route without login)
- `user/ role /me`: user Profile (You can't access this route without login)
- `/register`: redirect to the register page
- `/login`: redirect to the login page
- `/forgetPassword`: redirect to the forgot password page
- `/setpassword/`:token: redirected to a reset password page automatically after you request a forget password
- `/resetpassword`: redirected to a reset password page automatically after you request a reset password