# Making a Release

Once a project has been [configured](configuration.md) to use `gha-scala-library-release-workflow`,
a release can be performed by any GitHub user with `write` access to the repo, simply by triggering
the release workflow.

Here's a video of that in action _(full-screen the video to see all details)_:

https://github.com/guardian/gha-scala-library-release-workflow/assets/52038/ec18f213-5d85-4eff-9742-2a158d79b04b

## Walkthrough of steps

### Navigate to `Run workflow`
* Click on the `Actions` tab in your repo:<br>
  ![image](https://github.com/guardian/gha-scala-library-release-workflow/assets/52038/37c851d8-20a8-44b6-a5f4-b3b7b1b3c4de)
* Select the `Release` workflow from the list of workflows on the left-hand side of the page:<br>
  ![image](https://github.com/guardian/gha-scala-library-release-workflow/assets/52038/a9ee9dd8-5443-41f6-b335-3b9ecf3e3b1d)
* Click on `Run workflow` on the right-hand side of the blue _"This workflow has a workflow_dispatch event trigger."_ bar:<br>
  ![image](https://github.com/guardian/gha-scala-library-release-workflow/assets/52038/4f25745a-207d-4d40-b697-d488918930f0)

### Choose release type
![image](https://github.com/guardian/gha-scala-library-release-workflow/assets/52038/b8669ae3-bb39-4ca6-b285-4eef3d3e341b)

Keep the branch set to the default (usually `main`).

* **Full release:** Leave `preview_pr` blank if your workflow offers the field.
* **Maven Central preview:** If your repository has [opted in](configuration.md#opt-in-to-maven-central-previews),
  enter an open PR number. The PR must come from the same repository.

Click the green `Run workflow` button. From the GitHub CLI, for example:

```sh
gh workflow run release.yml --ref main -f preview_pr=142
```

Before approving a preview deployment, open the workflow run's summary and review the PR and commit
linked by **Resolve release target**, including any changes to the build. The workflow builds that exact
commit. If the PR changes and you want a preview of the new head, dispatch a new run. The preview publishes
a `-PREVIEW` version and reports it on the PR without updating the default branch.

Legacy workflows that still permit branch dispatches can select the PR's branch directly. This does not
work with a default-branch-only release environment.

### Monitor the release
You've started a release! However, the GitHub UI can be slow to update, so **reload** the page, and then click on
the new workflow run to see its progress:<br>
![image](https://github.com/guardian/gha-scala-library-release-workflow/assets/52038/c9a20b42-9b5b-4161-82d0-0e1d6f2c9768)


### Why can't releases be triggered in another way?

One potentially elegant alternative way to trigger a release would be trigger the workflow when a
[GitHub Release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
is manually created by a developer.

Unfortunately that would require a Git release version tag to be previously created by the developer, and a
primary motivation of `gha-scala-library-release-workflow` is to avoid humans choosing release version numbers - because
humans are terrible at judging compatibility, and thus knowing what the correct
[semver version bump](https://www.scala-lang.org/blog/2021/02/16/preventing-version-conflicts-with-versionscheme.html#early-semver-and-sbt-version-policy)
should be.

If a human has manually chosen a version number before automated workflow occurs, we've already lost. Better to let the
workflow make automatic compatibility-based checks, and derive the new version number (and release tag) for itself.

The `gha-scala-library-release-workflow` automatically creates a GitHub Release, with automatically-generated release
notes, as part of the release process, so a GitHub Release is still created with each release.

### Troubleshooting

If the release fails after it's tagged the repo, or it's a new artifact, subsequent releases will search for that non existent version in
maven central when trying to do the compatibility check.

If it's due to a failed release or a new artifact e.g. first scala 3 version:
1. Update the `version.sbt` manually to be a suitable SNAPSHOT version (usually a major version).
1. Comment out or delete the `releaseVersion` key that's derived from a version compatibility check in the `build.sbt` file. It will likely look something like this: `releaseVersion := ReleaseVersion.fromAggregatedAssessedCompatibilityWithLatestRelease().value`. Some [examples](https://github.com/guardian/gha-scala-library-release-workflow/issues/33).
1. Run the release action again.
1. Add the `releaseVersion` key back in to the `build.sbt` file, possibly just by reverting the PR created in step 2.
