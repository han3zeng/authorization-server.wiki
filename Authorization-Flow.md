## Github / Google

#### Diagram
* src [Diagram](https://drive.google.com/file/d/1nBWTlk74tZHq4tnId3_jBjjAE_L_7vBU/view?usp=sharing)

#### Steps
* detail with each step
  - step 1
    * create a state with csrfKey which is used for preventing CSRF
    * request with client_id
    * oatuh-provider provide customized authorization page for user to authorize web app
  - step 2
    * return authorization code in query string
    * check if the csrfKey is consistent
    * redirect page based on redirect_uri
  - step 3
    * authorization code in body
    * request access token with client_secret
  - step 4
    * return access token in body
  - step 5
    * request user profile with access token in Authorization header
  - step 6
    * 
  - step 7
    * the user schema includes access token 
  - step 8
    * access token in body
  - step 9
    * access token in Authorization header
  - step 10
    * fetch profile that matched with access token
  - step 11
    * 
  - step 12
    * resource server set access token in cookie
    * front end web app store user profile in localstorage


#### Refs
* [auth flow - oracle](https://docs.oracle.com/cd/E50612_01/doc.11122/oauth_guide/content/oauth_flows.html)
* [auth flow - howtodoinjava](https://howtodoinjava.com/spring-boot2/oauth2-auth-server/)


## Account

#### Steps
1. 
2. 
  * store password in hash
  * the url in email includes redirect path and authorization code in query string
3. 
  * web app send auth code in body to authorization server
4.
  * auth server return accessToken in response body
