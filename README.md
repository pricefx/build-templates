# CI Templates

To use, add this to the top of your `.gitlab-ci.yml` file:
```
include:
  - project: 'logic/build-templates'
    ref: master
    file: '/test+sonar+codenarc+deploy/.gitlab-ci.yml'
```

To use partition deployment, add a block like so for each partition you wish to allow deployment for:
```
deploy-qa: #name your job appropriately
  extends: .deploy #do not change
  only:
    - qa #set which git branch is for this partition
  variables:
    PARTITION: some-qa #set your partition name
    URL: https://qa.pricefx.eu #set the url of your partition
```

Notes:
1. You should set the name of the job to correspond to your partition, eg. `deploy-qa` or `deploy-prod`
1. You must set the PARTITION and URL variables for your environment
1. You must set which branch to use for the source under `only` section 