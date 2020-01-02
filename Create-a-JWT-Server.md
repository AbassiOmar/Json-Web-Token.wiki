The aim of this project is to create a JWT claims based on user credentials. 
The project is  a standard MVC application with Individual User Accounts as Authentication.


we w'll start with the JWT parameters in our app.settings file

     `  "JwtIssuer": {`
         `"Issuer": "JwtServer",`
         `"ValidFor": 30,`
         `"SecretKey": "@security:secretKey!"`
        `}    `

then we applied the DI (dependency injection) to mapping the configuration of our JWT server
  in ConfigureServices we add the following code : 
            
     `       services.Configure<JwtIssuer>(Configuration.GetSection(nameof(JwtIssuer)));`
            `services.AddTransient<IJwtIssuerOptions, JwtIssuerFactory>();`

and add one interface and 2 public class IJwtIssuerOptions,JwtIssuer,JwtIssuerFactory

![UmlDiagrammConfigJWT](https://user-images.githubusercontent.com/16887977/71672016-0ebe5680-2d75-11ea-9a80-101ee9bafc29.png)

* create controller to generate an acces token : 
  1. create JwtIssuerController in our project : 
  1. create a Login action :  find user by her email and create token
  1. create a methode to generate a access token : 
      * Create Issuer, Subject, Email,  Unique Id and IssuedAt claims.
      * Collect user roles (claims) from storage
      * Create JWT based on configuration parameters and secret key.
      * Send token to caller
     
