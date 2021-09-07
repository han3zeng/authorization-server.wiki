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

#### Diagram
* [src](https://drive.google.com/file/d/17pM-gCTQn-0dTNMwttlbvdBn33FL-aSk/view?usp=sharing)

#### Steps
- step 1
  * with email, name, password

- step 2
  * store password in hash
  * the pending user will be used to validate auth code later

- step 3
  * email url include
    * redirect path
    * query string
      * state
        * `{ service: account }`
      * auth code
- step 4
  * auth code in request body

- step 5
  * create access token
  * delete pendingUser
  * create a user

- step 6
  * 

- step 7
  * pass access token via Authorization header

- step 9
  * set access token in cookie

- step 10
  * front end web app store user profile in localStorage
