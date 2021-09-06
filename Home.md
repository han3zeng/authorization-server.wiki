## OAuth Implementation References

* Github
  * [step by step - official](https://docs.github.com/en/developers/apps/building-oauth-apps/authorizing-oauth-apps)
  * [implementation - graphql](https://www.graphql.college/implementing-github-oauth-flow)

* Google
  * [step by step - official](https://developers.google.com/identity/protocols/oauth2/web-server)
  * [credential](https://developers.google.com/identity/gsi/web/reference/js-reference#credential)
  * [code sample](https://developers.google.com/identity/protocols/oauth2/web-server)
  * [google OAuth scope](https://developers.google.com/identity/protocols/oauth2/scopes)
  * [how to validate ID token](https://developers.google.com/identity/protocols/oauth2/openid-connect#validatinganidtoken)

## Database
* how to set up and connect to Atlas: [ref](https://www.freecodecamp.org/news/get-started-with-mongodb-atlas/)


## CI/CD Pipeline
* my experience from portfolio-and-trial
  * gihub -> travisCI -> app engine
    * github push
    * travisCI
      * test and build
      * deploy

* optimal case
  * github: push
  * github action: test -> confirm -> merge -> build -> deploy to end service (google cloud run, app engine, etc)

* The pipe line for this project
  * push -> github -> Cloud Build -> Cloud Run
    * no test

* refs
  * [Build and Deploy Manually](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/nodejs)
  * [Continuous Deployment with cloud build](https://cloud.google.com/run/docs/continuous-deployment-with-cloud-build)

## Terms
* OAuth: a protocol for authorization
* JWT: a token format
* Bearer Token: a type of token
* access token: the token that is used for authorization
