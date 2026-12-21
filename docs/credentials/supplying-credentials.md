# Supplying Credentials

Any repo that wants to use `gha-scala-library-release-workflow` needs to supply release credentials
to the workflow:

* [Sonatype Central Portal](https://central.sonatype.org/publish/generate-token/) user token
* [PGP signing key](https://central.sonatype.org/publish/requirements/gpg/) - used for signing artifacts, and
  the Git release tag.
* [GitHub App private key](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps) - used
  for jobs in the release workflow to authenticate & perform actions as the GitHub App with the GitHub API.

### Configure a protected environment

Under **Settings → Environments**, create a `release` environment. Allow deployments only
from `main` (or the repository's default branch), add the owning team as required reviewers,
and enable **Prevent self-review**. Add these environment secrets:

* `SONATYPE_TOKEN` in `username:password` format
* `PGP_PRIVATE_KEY` as an ASCII-armored private key
* `GITHUB_APP_PRIVATE_KEY` as a PEM private key

Use the [caller workflow example](../configuration.md#github-workflow) to pass `ENVIRONMENT: release`
and the three named secrets. GitHub Actions uses the environment values for jobs that select the
environment. Once you've verified the protected release, remove any legacy release credential grants.

### Existing Guardian callers

During migration, callers without `ENVIRONMENT` can keep mapping these organisation secrets to the
reusable workflow's three secret inputs:

| Workflow secret | Guardian organisation secret |
| --- | --- |
| `SONATYPE_TOKEN` | `AUTOMATED_MAVEN_RELEASE_SONATYPE_TOKEN` |
| `PGP_PRIVATE_KEY` | `AUTOMATED_MAVEN_RELEASE_PGP_SECRET` |
| `GITHUB_APP_PRIVATE_KEY` | `AUTOMATED_MAVEN_RELEASE_GITHUB_APP_PRIVATE_KEY` |

Access is managed in [`guardian/github-secret-access`](https://github.com/guardian/github-secret-access).
Repositories using these grants need the `production` topic. See the
[example access request](https://github.com/guardian/github-secret-access/pull/24).

### Generating new credentials

See the docs on [generating new credentials](generating-credentials.md) if your organisation is working with
`gha-scala-library-release-workflow` for the very first time, or if you need to rotate the shared credentials.
