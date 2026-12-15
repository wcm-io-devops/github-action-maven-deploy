<img src="https://wcm.io/images/favicon-16@2x.png"/> github-action-maven-deploy
======

Composite GitHub Action that deploys Maven artifacts.

Usage example:

```yaml
# Deploy snapshots to Sonatype OSS repository

name: Deploy

concurrency: ${{ github.workflow }}

on:
  push:
    branches:
      - develop
  workflow_dispatch:

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
      - name: Maven Deploy
        uses: wcm-io-devops/github-action-maven-deploy@v1
        with:
          java-version: 21
          maven-executable: ./mvnw
          sonatype-username: ${{ secrets.SONATYPE_USERNAME }}
          sonatype-password: ${{ secrets.SONATYPE_PASSWORD }}
```

For all parameters, see [action.yml](action.yml).

Maven dependencies are cached per OS, architecture, Java version, and hash of POMs, Maven extensions, and `.maven-settings.xml`. If that hash changes, an earlier cache for the same OS, architecture, and Java version can be restored. Maven Wrapper distributions are cached separately when wrapper properties are present. GitHub Actions cache scope restrictions apply.

## Maven goals and arguments

The Maven call is composed of these inputs, in this order:

| Input | Purpose |
|-------|---------|
| `maven-args` | Maven command line parameters, one per line |
| `maven-additional-args` | Additional parameters, added to the defaults of `maven-args` |
| `maven-goals` | Maven goals to execute |

Setting `maven-args` replaces the whole default list (see [action.yml](action.yml) for the defaults). To only add parameters and keep the defaults, use `maven-additional-args`:

```yaml
with:
  maven-additional-args: |
    -Dfoo=bar
```

The default `maven-args` include `--ignore-transitive-repositories`, which ignores remote repositories introduced by transitive dependencies. This requires Maven 3.9.7 or later. If you override `maven-args`, include the option there to retain this behavior.

### Deprecated: `maven-deploy-args`

`maven-deploy-args` (goals and parameters in one string) is deprecated. If it is set, it replaces `maven-args` and `maven-goals`, `maven-additional-args` is appended after it, and a warning is logged. To migrate, move the goals to `maven-goals` and the parameters to `maven-args`, one per line.

## Releasing

Push a stable `vX.Y.Z` tag to release. The floating `vX` and `vX.Y` tags are updated automatically by [github-action-update-version-tags](https://github.com/wcm-io-devops/github-action-update-version-tags).
