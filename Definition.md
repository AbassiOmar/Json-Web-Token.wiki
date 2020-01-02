1. Definition
   JWT (JSON WEB TOKEN) is an open standard  ([RFC 7519](https://tools.ietf.org/html/rfc7519)) for securely transmitting  information between parties as a json object JWT can be signed using secret (HMAC algo.) or public/private key pair using RSA or ECDSA 
we can use JWT for Authorization or exchange information
 # JWT structure : 
   * header
   * payload
   * signature
  ## header :  
contains tow parts the type of the token and digning algorithm  used  example : {"alg": "HS256","typ":"JWT"}
  ## Payload :
    this part contain the claims we can found three types of claims registred,private and public
             
     1.  Registred claim: 
       These are a set of predefined claims which are not mandatory but recommended 
           * iss Issuer Identifies who issued the JWT.
           * sub Subject Identifies the principal (read user) of the JWT.
           * aud Audience Identifies recipients the JWT is intended for.
           * exp Expiration Sets the expiration date and when expired the JWT must be refused.
           * nbf Not before. Sets the date before the JWT may not be used.
           * iat Issued at. Sets the date when the JWT was created.
           * jti Unique identifier for the JWT. 
             Use for a one time token and prevent token replay.

       => All registered claims dates are in the Unix Epoch date format 
and describe the seconds after UTC time 1 January 1970.

     2. Public Claims : 
         Public claims contain more general information for example 'name'. 
         Public names are also registered to prevent 
         collision with other claims.

     3. Private Claims: 
         A private claim is agreed between issuer and audience. 
         Always check if a private claim does not collide with existing claims. 
         The claim 'role' is private claim example we will use later on.
   ## Signature: 
 To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.
 
 `var headerAndPayload = base64Encode(header) + "." + base64Encode(payload);`
`var secretkey = "@everone:KeepitSecret!";`
`signature = HMACSHA256(headerAndPayload, secretkey);`
