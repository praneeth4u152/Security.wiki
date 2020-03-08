https://www.devglan.com/spring-security/spring-boot-oauth2-angular
https://dzone.com/articles/secure-spring-rest-with-spring-security-and-oauth2

Oauth2 has  4 roles :
Resource Owner: User
Client: Application like Angular
Resource Server: API 
Authorization Server: API - responsible for generation of tokens

OAuth2 Grant Types:(Authorization Code,Password,Client credentials,Implicit)
Following are the 4 different grant types defined by OAuth2
Authorization Code: used with server-side Applications
Implicit: used with Mobile Apps or Web Applications (applications that run on the user's device)
Resource Owner Password Credentials: used with trusted Applications, such as those owned by the service itself
Client Credentials: used with Applications API access

Authorization Server
--------------------
create a Authorization server :
Class extends AuthorizationServerConfigurerAdapter and is responsible for generating tokens,Annotate class with 

@EnableAutherization server enables authorization server which implements authorizationserverconfigureAdapter

This class overrides configure method to generate accesstoken and refresh oken once validty expires

@Bean
tokenStore() gives TokenStore i.e. new JWTTokenStore .

@Bean
accessTokenConverter() can be used to add custom signature to make token more stronger
@EnableAuthorizationServer .
JwtAccessTokenConverter is used to convert encoded jwt token and oauth authentication information .Add a custom signature to make JWT token more strong 


@Override
	public void configure(ClientDetailsServiceConfigurer configurer) throws Exception 
	
@Override
	public void configure(AuthorizationServerEndpointsConfigurer endpoints) 
	
	
Resource Server
---------------
@EnabeResourceServerConfigure implements Resource serverCOnfigurerAdapter 
Ths class overrides configure method hich has httpSecut=rity as input parameters

ResourceServerConfigurerAdapter checks the authenticity and allows access to resources i.e. Rest API once authenticity is valid
	
@Override
	public void configure(HttpSecurity http) throws Exception 
	
	We have configure method where we restrict incoming request with specific headers and roles autherization
	
	
Spring Security
---------------
@EnableWebSecurity : Enables spring security web security support.
@EnableGlobalMethodSecurity : Support to have method level access control such as @PreAuthorize @PostAuthorize

This class extends WebSecurityConfigurerAdapter to provide spring security to application 
	Where we provide what requests to be allowed access and csrf disable inside configure(HttpSecurity http) method
