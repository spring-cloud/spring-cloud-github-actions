# Deploy Workflow

A reusable GitHub Actions workflow for building and deploying Spring Cloud projects. It uses centralized configuration to determine which branches and JDK versions to build, then runs Maven with the appropriate profiles for each matrix combination.

## Description

The workflow is designed to be called from Spring Cloud project repositories via `workflow_call`. It:

- **Determines the build matrix** using the [determine-matrix](../actions/determine-matrix/README.md) action and [`config/projects.json`](../../config/projects.json), supporting both OSS and commercial repository variants
- **Builds each branch × JDK combination** in parallel with a matrix strategy
- **Deploys artifacts and docs** only for designated JDK versions (e.g., JDK 8 when present, otherwise JDK 17), while other JDK versions run `install` only
- **Supports custom build commands** so callers can override the default Maven behavior

The workflow configures Maven settings for Artifactory (OSS and optional commercial), checks out the correct branch, sets up the JDK, and runs either the default Maven deploy/install or a custom command.

## Requirements

- The calling repository must use Maven with a `mvnw` wrapper
- Required secrets must be configured in the calling repository (or passed from the caller)

## Inputs

| Input | Description | Required | Type |
|-------|-------------|----------|------|
| `branches` | Branch(es) to build — single branch or comma-separated list (e.g. `main,3.3.x,3.2.x`). Empty uses ref or scheduled config. | No | string |
| `custom_build_command` | Custom run command for the build step (overrides default Maven command). Supports multi-line. | No | string |
| `runs_on` | Runner to use for the build job. Builds that reach commercial Artifactory **must** set this — see below. | No | string (default: `ubuntu-latest`) |
| `build_docs` | Include the `docs` profile in the deploying build. Set to `false` for branches whose version cannot produce a parseable Antora component version — see below. | No | boolean (default: `true`) |
| `timeout_minutes` | Timeout for each build job. Raise it for projects whose reactor does not finish in the default hour on a single runner. GitHub caps a job at 360. | No | number (default: `60`) |
| `pin_docker_api_version` | Pin the docker-java API version to 1.44 so Testcontainers < 1.21.4 works on Docker 29 runners — see below. | No | boolean (default: `false`) |
| `maven_central_mirror_url` | Maven Central mirror for commercial builds. Defaults to the `COMMERCIAL_MAVEN_CENTRAL_MIRROR_URL` organization variable. Commercial repositories only — see below. | No | string (default: the variable) |

### Maven Central mirror (commercial repositories)

For commercial repositories (`is-commercial-repo`), two steps from [`spring-io/maven-central-mirror-action`](https://github.com/spring-io/maven-central-mirror-action), pinned to the `v0.0.1` commit, run before anything resolves dependencies:

1. **Blackhole Maven Central** — always runs. It points `repo.maven.apache.org` and `repo1.maven.org` at unroutable addresses, so a build that bypasses the mirror fails with `Connection refused` instead of silently using Central.
2. **Configure Maven Central mirror** — runs when a mirror URL is set. It routes Maven (`MAVEN_ARGS`/`MAVEN_CONFIG` `--global-settings`), the Maven wrapper distribution (`MVNW_REPOURL`) and Gradle through the mirror.

The URL is the `maven_central_mirror_url` input, falling back to the `COMMERCIAL_MAVEN_CENTRAL_MIRROR_URL` organization variable. Variables reach a reusable workflow from the *caller's* context, so nothing needs forwarding — but the variable's repository access must include the repository. Credentials are `MAVEN_CENTRAL_MIRROR_USERNAME`/`MAVEN_CENTRAL_MIRROR_PASSWORD`, defaulting to `COMMERCIAL_ARTIFACTORY_USERNAME`/`COMMERCIAL_ARTIFACTORY_PASSWORD`.

**Because the blackhole does not depend on the mirror, a commercial build with no URL configured cannot reach Maven Central at all.** A missing variable shows up as `Connection refused`, not as a quiet fallback.

**Old Maven wrappers.** A branch whose wrapper is the old takari one (`.mvn/wrapper/maven-wrapper.properties` has an `io/takari/maven-wrapper` `wrapperUrl`) ignores `MVNW_REPOURL` and downloads Maven straight from the `distributionUrl`, which the blackhole refuses. Update such branches' wrapper (see [update-maven-wrapper](README-update-maven-wrapper.md)) before building them here.

The mirror is served from commercial Artifactory, so these builds also need a commercial runner — see below.

### `runs_on` and commercial Artifactory

**Commercial Artifactory (`usw1.packages.broadcom.com`) only serves requests from runners in the `spring-enterprise-builds` group.** A GitHub-hosted runner is refused at the network layer with **`403 Forbidden`** — before authentication is even attempted, and therefore *regardless of whether the credentials are correct*.

This matters for any branch carrying `release-ci-settings.xml`, i.e. `<major>.<minor>.x-internal` and `release/<version>` branches, whose dependencies resolve from commercial Artifactory. Those builds must pass a commercial runner label, currently `ubuntu-latest-2-8-usw1`. The `ci-release.yml` generated by [`add-commercial-release-files`](../actions/add-commercial-release-files/action.yml) does this already.

The failure is easy to misread, so it is worth knowing the signature:

- **`403`** — the request never got past the network boundary. Almost always the wrong runner, **not** a credentials problem. Maven will still report having offered Basic auth (`Using connector ... with username=***`), which makes it look like a rejected password.
- **`401`** — genuinely about credentials. Note that a *scattering* of 401s in a healthy build is normal: Maven does not send credentials preemptively, so the first request to a repository is anonymous and expects a 401 challenge before retrying authenticated.

A project delegating to its own reusable workflow rather than to `deploy.yml` has to thread the runner through itself — see the `runs-on` input on `spring-cloud-kubernetes`'s `maven.yaml`.

### `build_docs`

The deploying JDK normally builds with `-Pdocs,deploy,spring`. The `antora-component-version` Maven plugin derives the Antora component version from the project version by stripping **only** `-SNAPSHOT`, so a `-INTERNAL-SNAPSHOT` project version yields e.g. `5.0.3-INTERNAL`. `@springio/antora-extensions` then rejects it — it requires `X.Y.Z[.W][-RC<n>|-M<n>]` — and the build fails with `FATAL (antora): Cannot parse version`.

The plugin exposes no configuration for this (its only mojo parameter is `project`), so the component version cannot be overridden on the command line. Setting `build_docs: false` drops `-Pdocs` from the deploy command instead, which is what the commercial release CI (`ci-release.yml`, added by [`add-commercial-release-files`](../actions/add-commercial-release-files/action.yml)) does for `-internal` and `release/` branches.

Non-deploying JDK legs never include the docs profile, so they are unaffected.

### `pin_docker_api_version`

Docker 29 (on `ubuntu-latest` since the Ubuntu 26.04 image) rejects Docker API versions below 1.44. Testcontainers 1.x before 1.21.4 (and 2.0.0–2.0.1) falls back to API 1.32 when none is configured, so builds fail with `client version 1.32 is too old` / `Could not find a valid Docker environment`. Setting this to `true` writes `api.version=1.44` to `~/.docker-java.properties` before Maven runs (an existing `api.version` is left alone). It requires Docker 25+ on the runner. See [testcontainers-java#11212](https://github.com/testcontainers/testcontainers-java/issues/11212).

```yaml
    with:
      pin_docker_api_version: true
```

## Secrets

| Secret | Description | Required |
|--------|-------------|----------|
| `ARTIFACTORY_USERNAME` | Username for OSS Artifactory (repo.spring.io) | Yes |
| `ARTIFACTORY_PASSWORD` | Password for OSS Artifactory | Yes |
| `COMMERCIAL_ARTIFACTORY_USERNAME` | Username for commercial Artifactory | No (required for *-commercial repos) |
| `COMMERCIAL_ARTIFACTORY_PASSWORD` | Password for commercial Artifactory | No (required for *-commercial repos) |
| `MAVEN_CENTRAL_MIRROR_USERNAME` | Maven Central mirror username. Defaults to `COMMERCIAL_ARTIFACTORY_USERNAME` | No |
| `MAVEN_CENTRAL_MIRROR_PASSWORD` | Maven Central mirror password. Defaults to `COMMERCIAL_ARTIFACTORY_PASSWORD` | No |
| `DOCKERHUB_USERNAME` | Docker Hub username | Yes |
| `DOCKERHUB_TOKEN` | Docker Hub token | Yes |

## How It Works

1. **Setup job**: Runs the [determine-matrix](../actions/determine-matrix/README.md) action to produce a matrix of `branch`, `java-version`, and `has-jdk8` from [`config/projects.json`](../../config/projects.json).
2. **Build job** (matrix): For each matrix entry:
   - Checkout the branch, set up the JDK, blackhole Maven Central and configure the mirror (commercial only), configure Maven and Docker Hub
   - Decide whether this combination should deploy (and use the docs profile) based on `has-jdk8` and `java-version`
   - Run either:
     - **Build**: `./mvnw clean install -Pspring -B -U` when not deploying
     - **Build and deploy**: `./mvnw clean deploy -Pdocs,deploy,spring -B -U` for the designated deploy JDK
     - **Custom build command**: The caller-provided command, if set

Deploy and docs are enabled for one JDK per branch (JDK 8 if the branch has JDK 8, otherwise JDK 17).

## Usage

### Basic usage from a Spring Cloud repo

In your project’s `.github/workflows/ci.yml`:

```yaml
jobs:
  deploy:
    uses: spring-cloud/spring-cloud-github-actions/.github/workflows/deploy.yml@v1
    with:
      branches: ${{ inputs.branches }}
      runs_on: ${{ inputs.runs_on }}
    secrets:
      ARTIFACTORY_USERNAME: ${{ secrets.ARTIFACTORY_USERNAME }}
      ARTIFACTORY_PASSWORD: ${{ secrets.ARTIFACTORY_PASSWORD }}
      DOCKERHUB_USERNAME: ${{ secrets.DOCKERHUB_USERNAME }}
      DOCKERHUB_TOKEN: ${{ secrets.DOCKERHUB_TOKEN }}
```

For commercial projects, also pass `COMMERCIAL_ARTIFACTORY_USERNAME` and `COMMERCIAL_ARTIFACTORY_PASSWORD`.

#### Triggering The Workflow

You can trigger the workflow from a variety of events.  Most repos will want to trigger the workflow on pushes, a schedule, and a manual trigger.

```yaml
on:
  push:
    branches:
      - main
      # other supported branched
      - 4.3.x
      - 4.2.x

  # Scheduled builds run daily at midnight UTC
  schedule:
    - cron: '0 0 * * *'

  # Manual trigger with optional branch override
  workflow_dispatch:
    inputs:
      branches:
        description: "Which branch should be built (can be a comma-separated list of branches)"
        required: true
        default: 'main'
        type: string
```

There are a few things to note about how the schedule and push triggers work on GitHub.

##### Scheduled Triggers

**Scheduled triggers only get triggered from the repo's default branch.**
This means that if `main` is the default branch in your repo and you have the configuration above setup in your workflow, that there will not be any scheduled execution on the 4.3.x. and 4.2.x branches.  The `deploy.yaml` in this repo takes that into account.  When your workflow is triggered to run via a schedule event `deploy.yaml` will setup the matrix to build all supported branches configured in the projects.json.  When you look at the workflow in the GitHub Actions UI you will see something that looks like this for scheduled executions.

![scheduled_triggers.png](../../docs/images/scheduled_triggers.png)

Notice the workflow was triggered via a scheduled event, ran on the `main`
branch (which is the default branch in this repo) but it checked out and built all supported branches for this repo (determined via `projects.json`).

##### Push Triggers

Given that scheduled triggers only execute on the default branch and we can build all the other branches from the default branch it might not seem necessary to have a workflow on the other supported branches in the repo.  Unfortunately for push events the workflow needs to be present on the branch the push event occurred in order for it to execute.  **If you want to build and deploy your snapshots on push events to branches other than the default branch your workflow also needs to be in the `.github/workflows` folder on those branches.**

### Example caller workflow

A full example with `push`, `schedule`, and `workflow_dispatch` (including optional `branches` and `runs_on`) is in [examples/deploy.yml](../../examples/deploy.yml). Copy and adapt that file into your project’s `.github/workflows/deploy.yml`.

### Custom build command

To override the default Maven command:

```yaml
with:
  branches: ${{ inputs.branches }}
  custom_build_command: |
    if [[ "$SHOULD_DEPLOY" == "true" ]]; then
      ./mvnw clean deploy -Pdocs,deploy,spring -B -U
    else
      echo "Will not deploy artifacts"
    ./mvnw clean install -Pspring -B -U
    fi
```
When using a custom_build_command there is an environment variable named `SHOULD_DEPLOY` which indicates that the JDK being used is the one we should deploy snapshots from (currently JDK 8 if supported or JDK 17).  This is also the JDK
we should use to build docs.  This is why in the snippet above we call the `deploy` goal and add the `docs` and `deploy` profiles when `SHOULD_DEPLOY` is true.

## Configuration

Branch and JDK version behavior is driven by [config/projects.json](../../config/projects.json) and the [determine-matrix](../actions/determine-matrix/README.md) action. The workflow does not define branches or JDK versions itself; it only consumes the matrix produced by that action.

## See also

- [Determine Build Matrix action](../actions/determine-matrix/README.md) — builds the matrix from `config/projects.json`
- [Example caller workflow](../../examples/deploy.yml) — ready-to-adapt workflow for Spring Cloud projects
