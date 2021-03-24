# CI Templates

To use, add your chosen template to the top of your `.gitlab-ci.yml` file:

Template which runs unit tests, SonarQube analysis and PfxNarc issue reporting, and configurable Deployment:
```
include:
  - project: 'logic/build-templates'
    ref: master
    file: '/test+analyze+deploy/.gitlab-ci.yml'
```

Template which runs only unit tests and configurable Deployment:
```
include:
  - project: 'logic/build-templates'
    ref: master
    file: '/test+deploy/.gitlab-ci.yml'
```

To use partition deployment, add a block like so for each partition you wish to allow deployment for:
```
# Deploy dev branch to dev partition
deploy-dev:
  extends: .deploy
  when: manual
  only:
    - dev
  variables:
    PARTITION: partition-dev
    URL: https://dev.pricefx.eu

# Deploy qa branch to qa partition
deploy-qa:
  extends: .deploy
  when: manual
  only:
    - qa
  variables:
    PARTITION: partition-qa
    URL: https://qa.pricefx.eu

# Deploy master branch to prod partition
deploy-prod:
  extends: .deploy
  when: manual
  only:
    - master
  variables:
    PARTITION: partition
    URL: https://prod.pricefx.eu
```

Notes:
1. You should set the name of the job to correspond to your partition, eg. `deploy-qa` or `deploy-prod`
1. You must set the PARTITION and URL variables for your environment
1. You must set which branch to use for the source under `only` section 
