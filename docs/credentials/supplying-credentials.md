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

In your [caller workflow](../configuration.md#github-workflow), pin the reusable workflow to a
full 40-character commit SHA, pass `ENVIRONMENT: release` under `with`, and use `secrets: inherit`.
Once the protected release works, remove the repository's legacy release credential grants
(for Guardian repositories, in [`guardian/github-secret-access`](https://github.com/guardian/github-secret-access)).

### Generating new credentials

See the docs on [generating new credentials](generating-credentials.md) if your organisation is working with
`gha-scala-library-release-workflow` for the very first time, or if you need to rotate the shared credentials.
