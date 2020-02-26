https://www.devglan.com/spring-security/spring-boot-oauth2-angular

Oauth2 has  4 roles :
Resource Owner: User
Client: Application like Angular
Resource Server: API 
Authorization Server: API - responsible for generation of tokens

OAuth2 Grant Types:
Following are the 4 different grant types defined by OAuth2
Authorization Code: used with server-side Applications
Implicit: used with Mobile Apps or Web Applications (applications that run on the user's device)
Resource Owner Password Credentials: used with trusted Applications, such as those owned by the service itself
Client Credentials: used with Applications API access

create a Authorization server :
Class extends AuthorizationServerConfigurerAdapter and is responsible for generating tokens,Annotate class with @EnableAuthorizationServer .
JwtAccessTokenConverter is used to convert encoded jwt token and oauth authentication information .Add a custom signature to make JWT token more strong 


