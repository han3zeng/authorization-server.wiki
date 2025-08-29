## Github / Google

### Premise
Before our app can act on behalf of a user, two things must happen:

1. App registration & authentication:
Our app is registered on GitHub, giving it a client_id (public identifier) and client_secret (like a password). The app later uses these to authenticate itself when exchanging the authorization code for an access token.

2. User authentication & authorization:
The user must log in with their GitHub account (authentication) and explicitly approve the scopes our app requests (authorization). Only then does GitHub give our app an access token tied to that user.

---


### What actually happens

1. **App registration (not really “authentication”)**

   * You register your app on GitHub to get a `client_id` and `client_secret`.
   * This is **app identification and credentials setup**, not authentication per se.
   * Later, your app uses `client_id` + `client_secret` to prove “I really am this registered OAuth App” when it exchanges a `code` for an `access_token`.

2. **User authentication on GitHub**

   * When the user is redirected to `https://github.com/login/oauth/authorize?...`, if they’re not signed in, GitHub asks them to log in with their GitHub account.
   * This is the **user authentication step**: GitHub verifies *who the user is*.

3. **User authorization (consent screen)**

   * Still on GitHub, after login, the user sees a screen “Do you authorize this app to access XYZ scopes?”
   * If they accept, GitHub issues your app a temporary `code`, which your app exchanges (with its `client_secret`) for an **access token**.
   * That access token is what your app then uses to authenticate API calls *as that user*.



- References
   - [authentication](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authenticating-to-the-rest-api-with-an-oauth-app)
---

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

### Diagram
* [src](https://drive.google.com/file/d/17pM-gCTQn-0dTNMwttlbvdBn33FL-aSk/view?usp=sharing)

### Steps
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


### TODO
Step 8. “Return access token” (to Web App)

- Best practice: do not return raw GitHub tokens to frontend. Instead, issue your own session token or JWT for your frontend. If you pass GitHub’s access token directly, you risk exposing your GitHub credentials in the browser.

- Fix: Describe this as “Return session token (or set cookie)”, not “Return access token”.
