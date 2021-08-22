## CI CD Pipeline
* my experience from portfolio-and-trial
  * gihub -> travisCI -> app engine
    * github for merge
    * travisCI
      * test and build
      * deploy

* optimal case
  * github: push
  * github action: test -> confirm -> merge -> build -> deploy to end service (google cloud run, app engine, etc)

## refs
* [Build and Deploy Manually](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/nodejs)
* [Continuous Deployment with cloud build](https://cloud.google.com/run/docs/continuous-deployment-with-cloud-build)