# CI Templates

This CI template and instructions are for use in Pricefx partner projects where the partner has set up and is using their own GitLab implementation outside of the Pricefx GitLab instance.

The copy of this guide is also published in: [GitLab+Pipelines+for+Customer+Projects](https://pricefx.atlassian.net/wiki/spaces/KB/pages/2307162572/GitLab+Pipelines+for+Customer+Projects)

First, ensure that you have a `.gitlab-ci.yml` file in the root directory of your partner project.

Generate the file from Studio by right clicking on the root folder > Pricefx > Create '.gitlab-ci.yml'.
This will generate a file that refers to the common template from this repo which contains the common definition of the stages.

```yaml
include:
  - project: 'https://gitlab.pricefx.eu/public-tools/build-templates'
    ref: master
    file: '/partner-ci-support/gitlab/.gitlab-ci.yml'
```

For your partner project's `.gitlab-ci.yml` file, change the above `include:` section to be:

```yaml
include:
  - remote: 'https://gitlab.pricefx.eu/public-tools/build-templates/raw/master/partner-ci-support/gitlab/.gitlab-ci.yml'
```

This will allow your `.gitlab-ci.yml` file to reference the Pricefx partner master configuration.

This template provides:

 - **unit-tests** = Maven-based unit testing with JUnit reports
 - **pfxprobe** = Code quality analysis with enforced quality gate
 - **deploy** = Automatic deployment using pfxpackage tool

## Configurable Variables

The template supports these configuration variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `QUALITY_GATE` | `"critical"` | Severity threshold for code quality failures. Options: `info`, `minor`, `major`, `critical` |
| `COMPONENT_FOLDER` | `".PfxComponents"` | Folder containing reusable Pricefx package modules |

## Deployment Jobs

For each partition you want to deploy to, add a job block like:

```yaml
deploy-dev:
  extends: .deploy
  when: manual
  only:
    - dev
  variables:
    PARTITION: partition-dev
    URL: https://dev.pricefx.eu
```

**Required Setup:**

1. Name the job to match your partition (e.g., `deploy-qa`, `deploy-prod`)
1. Set `PARTITION` and `URL` variables for your target environment
1. Configure branch triggers using `only` section
1. Set **PFX_USER** and **PFX_PASS** as masked CI variables in GitLab:
    - If you are the admin: Navigate to Settings → CI/CD → Variables
    - If not: Contact a GitLab admin via MS Teams GitLab channel or log a support ticket under Access Management
    - Set `PFX_USER` to 'pfx.deploy'
    - Set `PFX_PASS` to a strong password (12+ chars, 1 digit, 1 capital)
    - Create 'pfx.deploy' user with admin privileges in each target partition

**Deployment Triggers:**

- `when: manual` - Job created but requires manual trigger (recommended for DEV)
- `when: always` - Auto-triggers on branch update (recommended for QA/PROD)

## Example Configuration

Complete partner project CI configuration with unit tests, quality gate, and three-tier deployment:

```yaml
include:
  - remote: 'https://gitlab.pricefx.eu/public-tools/build-templates/raw/master/partner-ci-support/gitlab/.gitlab-ci.yml'

variables:
  QUALITY_GATE: "major"  # Fail pipeline on major+ issues
  COMPONENT_FOLDER: ".PfxComponents"

deploy-dev:
  extends: .deploy
  when: manual
  only:
    - dev
  variables:
    PARTITION: partition-dev
    URL: https://dev.pricefx.eu

deploy-qa:
  extends: .deploy
  when: always
  only:
    - qa
  variables:
    PARTITION: partition-qa
    URL: https://qa.pricefx.eu

deploy-prod:
  extends: .deploy
  when: always
  only:
    - master
  variables:
    PARTITION: partition
    URL: https://prod.pricefx.eu
```

**Pipeline Behavior:**
- Runs on merge requests, protected branches, or branches matching `dev|develop|qa|master`
- Deploys project root contents plus all subdirectories in `COMPONENT_FOLDER`
- Quality gate failures block pipeline when threshold is exceeded
- Uploads the full `.pfxprobe/` artifact directory (`codeclimate.json`, SARIF, quality markdown)
