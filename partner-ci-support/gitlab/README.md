# CI Templates

This CI template and instructions are for use in Pricefx partner projects where the partner has set up and is using their own Gitlab implementation outside of the Pricefx Gitlab instance.

The copy of this guide is also published in: [GitLab+Pipelines+for+Customer+Projects](https://pricefx.atlassian.net/wiki/display/LEARN/GitLab+Pipelines+for+Customer+Projects)

First, ensure that you have a `.gitlab-ci.yml` file in the root directory of your partner project.

Generate the file from Studio by right clicking on the root folder > Pricefx > Create ‘.gitlab-ci.yml’.
This will generate a file that refer to the common template .gitlab-ci.yml from this repo which contains the common definition of the stages.
```
include:
  - project: 'https://gitlab.pricefx.eu/public-tools/build-templates'
    ref: master
    file: '/partner-ci-support/gitlab/.gitlab-ci.yml'
```

For your .gitlab-ci.yml file for the partner project, change the above 'include:' section to be:

include:
  - remote: 'https://gitlab.pricefx.eu/public-tools/build-templates/raw/master/partner-ci-support/gitlab/.gitlab-ci.yml'

This will allow your .gitlab-ci.yml file to reference back to the Pricefx partner master configuration.

This template 'test+analyze+deploy' says it will run:

 - test = automatic unit testing
 - analyze = PfxProbe analysis
 - deploy = automatic deployment using the pfxpackage tool

For each partition you want to use the automatic deployment for, there will be a block like:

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
1. **PFX_USER** and **PFX_PASS** CI variables must be set up by Gitlab admin as [ CI variables in the repository settings](https://docs.gitlab.com/ee/ci/variables/#add-a-cicd-variable-to-a-project). If you are the admin of the repo, you can do this fully on you own.
    - Contact a Gitlab admin to add these CI variables to your repo by either via Gitlab channel on MS Teams or by logging a support ticket under Access Management category.
    - Ask to set **PFX_USER** to 'pfx.deploy' and **PFX_PASS** to a strong password (at least 12 characters, at least 1 digit, at least 1 capital letter).
    - Create a user account 'pfx.deploy' which has admin privileges in each of the partitions where you want to enable deployment and set the password provided by Gitlab admin.
1. If you want to change the deployment behaviour, you can use:
    - `when: always`: automatically triggers the deployment when the git branch is updated
      - Preferred for QA/PROD, where merge to branch should always trigger a deployment
    - `when: manual`: creates the job, but needs to be manually triggered in gitlab in order to run
      - Preferred for DEV, where you don't normally want to deploy to partition, but can have the manual option there if you need it

A typical partner project CI file with unit test + analyze + deployment stages (for 3 partitions) would look like so:

```
include:
  - remote: 'https://gitlab.pricefx.eu/public-tools/build-templates/raw/master/partner-ci-support/gitlab/.gitlab-ci.yml'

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
