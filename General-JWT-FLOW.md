in our application w'll create a server (JWTIssuer ) for befin to create a JWT token

here is the scenario for our application and the basic JWT flow

* The user enters the login credentials on the web application.

* The web application send the login credentials to JWT issuer and ask for a JWT claim.

* JWT issuer validates login credentials with user database.

* JWT issuers creates JWT based on claims and roles from user database and add the 'exp' (Expires) claim for limited 
lifetime (30 minutes).

* JWT issuer sends the JWT to web application.

* Web application receives JWT and stores it in an authentication cookie.

* Web application verifies JWT and parses payload for authentication and  authorization.

* Web application adds JWT to REST service calls.



![generalJwtflow](https://user-images.githubusercontent.com/16887977/71670746-30b5da00-2d71-11ea-831d-933353bf2690.png)
