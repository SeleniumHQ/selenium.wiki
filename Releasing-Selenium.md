# Release Criteria

While Selenium code is tied to Chrome versions, the goal is to release a minor version of Selenium between [Early Stable](https://chromereleases.googleblog.com/search/label/Early%20Stable%20Updates) and [Stable](https://chromereleases.googleblog.com/search/label/Stable%20updates) release dates as specified in [Chromium Release Schedule](https://chromiumdash.appspot.com/schedule). Make sure the release you are targeting has been announced on the [Release Blog](https://chromereleases.googleblog.com/search/label/Desktop%20Update).

* Communicate in Selenium Chat a reminder of the upcoming release
* Blockers should be tracked in the applicable [Release Milestone](https://github.com/SeleniumHQ/selenium/milestones)
* Check [Pull Requests](https://github.com/SeleniumHQ/selenium/pulls) for anything that needs to be added to the milestone
* Check [Renovate Dashboard](https://github.com/SeleniumHQ/selenium/issues/13964) for anything that should be updated before release
* Ensure CI is passing, both [RBE](https://github.com/SeleniumHQ/selenium/actions/workflows/ci-rbe.yml?query=branch%3Atrunk) and
[CI](https://github.com/SeleniumHQ/selenium/actions/workflows/ci.yml?query=branch%3Atrunk); note that the
[Scheduled CI](https://github.com/SeleniumHQ/selenium/actions/workflows/ci.yml?query=branch%3Atrunk+event%3Aschedule) are the only ones
guaranteed to have everything run.

# Automated Release

## Pre-release Workflow

Run the [Release Preparation workflow](https://github.com/SeleniumHQ/selenium/actions/workflows/pre-release.yml) with the target tag and Chrome channel.

Use `selenium-X.Y.0` for a full release. Use `selenium-X.Y.Z-language` for a patch release.

This workflow:
* Locks trunk for the duration of the release process
* Updates versions, dependencies, lockfiles, and changelogs for the requested release
* For full releases, updates CDP, pinned browsers, Selenium Manager, multitool binaries, Authors, and Rust changelogs
* Creates Release Preparation PR with all changes
* If this workflow fails, trunk will unlock and a message sent to the selenium-tlc Slack channel

## Merge PR

When all tests have passed, a member of the `selenium-tlc` team needs to use the GitHub UI option to bypass the release ruleset and merge the release preparation PR. GitHub will recognize the PR has been merged and automatically start the release workflow. The merge commit is the commit that gets tagged and released.

## Release Workflow

Merging the release preparation PR starts the [Release Selenium workflow](https://github.com/SeleniumHQ/selenium/actions/workflows/release.yml).

This workflow:
* Tags the release
* Publishes packages for the released bindings
* Publishes the GitHub Release and release assets when applicable
* Updates API docs for the released bindings
* Verifies published packages
* Unlocks trunk if everything is successful
* Bumps binding versions to nightly and publishes nightly packages
* Updates the release mirror for full releases
* If this workflow fails, trunk will **remain locked** and a message sent to the selenium-tlc Slack channel with failure details

## Recovering from Failures

The release workflow is not yet idempotent, so do not just rerun the whole workflow after a failure. Some steps can be accomplished via workflows, but some will need to be done locally. See the manual prerequisite steps below to ensure your system is set up for all commands.

For the full release, the automated workflow does not set the release tag until the GitHub Release is actually published, so make sure you are on the merged PR commit. Start from the failed [Release Selenium workflow](https://github.com/SeleniumHQ/selenium/actions/workflows/release.yml) run and identify which jobs completed successfully. The most likely failure is that one of the five binding releases did not publish. See what has been successfully published:

```sh
./go all:verify
# or, for a patch release:
./go <language>:verify
```

Address any errors and rerun the unsuccessful release locally with `./go <language>:release`

When publish step fails the following must still be done:
1. Publish unsuccessful bindings locally using: `./go <language>:release`
2. Generate Java and .NET packages with: `./go java:package && ./go dotnet:package`
3. Copy the files in `selenium/build/dist/` to the Draft GitHub Release
4. Verify and Publish the GitHub Release
5. Double check `./go all:verify`
6. Run the [Update Documentation workflow](https://github.com/SeleniumHQ/selenium/actions/workflows/update-documentation.yml) - select "all" for full releases
7. Run the [Unlock Trunk workflow](https://github.com/SeleniumHQ/selenium/actions/workflows/unlock-trunk.yml) before additional commits can be made to trunk.
8. Bump binding versions to nightly, and run updates to synchronize lockfiles and commit:
   ```sh
   ./go all:version nightly && ./go rust:version nightly
   ./go all:update && ./go rust:update
   git commit -am "[build] Reset versions to nightly after <tag> release"
   git push
   ```
9. Run  [nightly-release workflow](https://github.com/SeleniumHQ/selenium/actions/workflows/nightly.yml) so the nightly code isn't behind the released code
10. Run the [mirror-selenium-releases workflow](https://github.com/SeleniumHQ/selenium/actions/workflows/mirror-selenium-releases.yml).

# Manual Release

Prefer the automated release, but if you need to release all or part of Selenium locally, make sure you are on the commit from the merged release preparation PR before running any release commands.

## Prerequisites

### Java

1. [Setup a Sonatype Central account](https://central.sonatype.com/)
2. Generate a User Token; store username and password in `MAVEN_USER` and `MAVEN_PASSWORD`, or configure `~/.m2/settings.xml` with a `central` server.
3. Install GnuPG, generate a key and distribute it. See [Maven's GPG Instructions](https://central.sonatype.org/publish/requirements/gpg/).

### .NET

Be registered as an owner on [NuGet](https://www.nuget.org), then set `NUGET_API_KEY`.

### Ruby

Be registered as a gem owner on [RubyGems](https://rubygems.org), then set `GEM_HOST_API_KEY` or configure `~/.gem/credentials`.

### Python

Be registered as an Owner/Maintainer on [PyPI](https://pypi.org), then set `TWINE_PASSWORD` or configure `.pypirc`.

### JavaScript

Be registered as an Owner/Maintainer on [npmjs](https://npmjs.com), then configure `~/.npmrc` with an npm auth token.

## Release Preparation
The local equivalent to running the [Release Preparation workflow](https://github.com/SeleniumHQ/selenium/actions/workflows/pre-release.yml) is to run:
 ```
 ./go release_updates <tag> <channel>
 ```
For the tag, use `selenium-X.Y.0` for a full release and `selenium-X.Y.Z-language` for a patch release.
the release_updates task does not actually do the tagging, so also run:
```
git tag <tag>
git push origin <tab>
```

## Release

### Publish
The previous step has set the versions and the tag so all that is needed to publish is `./go all:release`
or: `./go <language>:release`.

The Java release task uploads to the Central Portal OSSRH-compatible API and requests automatic publishing. Check https://central.sonatype.com/publishing/deployments for status if the release task times out or returns an error.

Verify everything is correct with `./go all:verify` or `./go <language>:verify`

### GitHub Release
We only publish new [GitHub Releases](https://github.com/SeleniumHQ/selenium/releases) for minor version bumps, but if Java or .NET have patch version releases, add the binaries using step 3 below.
1. In GitHub UI set title, tag, target commit, generate release notes with previous minor tag
2. Paste the contents of `selenium/scripts/github-actions/release_header.md` at the top of the notes (above the generated list).
3. Copy the java and .NET binaries that were generated in the publish step from: `/selenium/build/dist/` into the assets section.
4. Publish

### Nightly
1. Bump the versions to nightly with `./go all:version nightly` or `./go <language>:version nightly`
2. Run `./go all:update` or `./go <language>:update` to fix lockfiles
3. Run `./go rust:version nightly && ./go rust:update` if it is a minor version
3. Commit and push the nightly version and dependency updates
4. Run  [nightly-release workflow](https://github.com/SeleniumHQ/selenium/actions/workflows/nightly.yml) so the nightly code isn't behind the released code
5. Run the [mirror-selenium-releases workflow](https://github.com/SeleniumHQ/selenium/actions/workflows/mirror-selenium-releases.yml).

### API Documentation
1. Run `./go all:docs` or `./go <language>:docs` which generates documentation and puts them in `build/docs/api/`
2. Checkout gh-pages branch
3. Copy files from `build/docs/api/` to `docs/api`

# Post-Release

* Update versions and dates in Documentation repo for examples and in `selenium-clients-and-webdriver-bindings.html`
* Announce in blog post and/or social media as necessary
