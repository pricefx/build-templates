# CI Templates

The copy of this guide is also published in: [GitLab+Pipelines+for+Customer+Projects](https://pricefx.atlassian.net/wiki/spaces/KB/pages/2307162572/GitLab+Pipelines+for+Customer+Projects)

First, ensure that you have a `.gitlab-ci.yml` file in the root directory of your project.

Generate the file from Studio by right clicking on the root folder > Pricefx > Create '.gitlab-ci.yml'.
This will generate a file that refers to the common template from this repo which contains the common definition of the stages.

```yaml
include:
  - project: 'public-tools/build-templates'
    ref: master
    file: '/test+analyze+deploy/.gitlab-ci.yml'
```

This template 'test+analyze+deploy' provides:

 - **unit-tests** = Maven-based unit testing with JUnit reports
 - **pfxprobe** = Code quality analysis with configurable quality gate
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
1. Set **PFX_USER** and **PFX_PASS** as masked CI variables in GitLab project settings:
    - Navigate to Settings → CI/CD → Variables
    - Set `PFX_USER` to 'pfx.deploy'
    - Set `PFX_PASS` to a strong password (12+ chars, 1 digit, 1 capital)
    - Create 'pfx.deploy' user with admin privileges in target partitions

**Deployment Triggers:**

- `when: manual` - Job created but requires manual trigger (recommended for DEV)
- `when: always` - Auto-triggers on branch update (recommended for QA/PROD)

## Example Configuration

Complete CI configuration with unit tests, quality gate, and three-tier deployment:

```yaml
include:
  - project: 'public-tools/build-templates'
    ref: master
    file: '/test+analyze+deploy/.gitlab-ci.yml'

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
