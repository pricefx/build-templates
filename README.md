# CI Templates

First, ensure that you have a `.gitlab-ci.yml` file in the root directory of your project.

Add a reference to the template to the top of your `.gitlab-ci.yml` file, the first lines in your CI file should look like so:
```
include:
  - project: 'logic/build-templates'
    ref: master
    file: '/test+analyze+deploy/.gitlab-ci.yml'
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
```

Notes:
1. You should set the name of the job to correspond to your partition, eg. `deploy-qa` or `deploy-prod`
1. You **must** set the PARTITION and URL variables for your environment
1. You **must** set which branch to use for the source under `only` section 
1. You **must** configure **PFX_USER** and **PFX_PASS** as [ CI variables in the repository settings](https://docs.gitlab.com/ee/ci/variables/#add-a-cicd-variable-to-a-project)
    - They must be set to the credentials of a user account which has admin privileges in each of the partitions where you want to enable deployment.
    - You may need to contact a Gitlab admin if you don't have priviliges to add CI vars to your repo. Seek help on the **Gitlab** channel on MS Teams
1. If you want to change the deployment behaviour, you can use:
    - `when: always`: automatically triggers the deployment when the git branch is updated
      - Peferred for QA/PROD, where merge to branch should always trigger a deployment
    - `when: manual`: creates the job, but needs to be manually triggered in gitlab in order to run
      - Preferred for DEV, where you don't normally want to deploy to partition, but can have the manual option there if you need it





A typical CI file with unit test + analyze + deployment stages (for 3 partitions) would look like so:

```
include:
  - project: 'logic/build-templates'
    ref: master
    file: '/test+analyze+deploy/.gitlab-ci.yml'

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
  when: always
  only:
    - qa
  variables:
    PARTITION: partition-qa
    URL: https://qa.pricefx.eu

# Deploy master branch to prod partition
deploy-prod:
  extends: .deploy
  when: always
  only:
    - master
  variables:
    PARTITION: partition
    URL: https://prod.pricefx.eu
```
