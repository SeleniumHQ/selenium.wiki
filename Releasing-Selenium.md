# Release criteria
While Selenium code is tied to Chrome versions, the goal is to release a minor version of Selenium between [Early Stable](https://chromereleases.googleblog.com/search/label/Early%20Stable%20Updates) and [Stable](https://chromereleases.googleblog.com/search/label/Stable%20updates) release dates as specified in [Chromium Release Schedule](https://chromiumdash.appspot.com/schedule). Make sure the release you are targeting has been announced on the [Release Blog](https://chromereleases.googleblog.com/search/label/Desktop%20Update)

* Communicate in Selenium Chat a reminder of upcoming releases
* Blockers should be tracked the applicable [Release Milestone](https://github.com/SeleniumHQ/selenium/milestones)
* Check [Pull Requests](https://github.com/SeleniumHQ/selenium/pulls) for anything that needs to be added to the milestone
* Ensure CI is passing, both [RBE](https://github.com/SeleniumHQ/selenium/actions/workflows/ci-rbe.yml?query=branch%3Atrunk) and 
[CI](https://github.com/SeleniumHQ/selenium/actions/workflows/ci.yml?query=branch%3Atrunk); note that the
[Scheduled CI](https://github.com/SeleniumHQ/selenium/actions/workflows/ci.yml?query=branch%3Atrunk+event%3Aschedule) are the only ones
guaranteed to have everything run.

# Prerequisites

<details>
<summary>Click to see Java prerequisites</summary>

## Java
1. Get a Sonatype account. Go through the [initial setup](https://central.sonatype.org/publish/publish-guide/#initial-setup) if you do not have a user
2. Request push access via this [ticket example](https://issues.sonatype.org/browse/OSSRH-61743).
3. Install GnuPG. Detailed instructions can be seen [here](https://central.sonatype.org/publish/requirements/gpg/). Follow the section that mentions how to distribute the GnuPG public key. GitHub also has good [instructions](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key) to generate a key.
4. Use `mvn -emp` to encrypt your passphrase
5. Make sure your `~/.m2/settings.xml` contains the following lines in the `<servers>` and `<settingsSecurity>` sections:
```
    <server>
        <id>sonatype-nexus-snapshots</id>
        <username>_your-username-for-oss.sonatype.org_</username>
        <password>_your-password_</password>
    </server>
    <server>
        <id>sonatype-nexus-staging</id>
        <username>_your-username-for-oss.sonatype.org_</username>
        <password>_your-password_</password>
        <settingsSecurity>
            <master>{your_encrypted_passphrase}</master>
        </settingsSecurity>
    </server>
```
</details>

<details>
<summary>Click to see .NET prerequisites</summary>

## .NET
To release a new version you will need to be registered as an owner on [Nuget](https://www.nuget.org)
Obtain an API Key and store it in NUGET_API_KEY environment variable
</details>

<details>
<summary>Click to see Ruby prerequisites</summary>

## Ruby
To release a new gem you will need to be registered as a gem owner on [rubygems.org](https://rubygems.org)
Generate an API key from rubygems and store it in `GEM_HOST_API_KEY` environment variable
</details>

<details>
<summary>Click to see Python prerequisites</summary>

## Python
To release a new version you need to be registered as a Owner/Maintainer on pypi.python.org
[Create a token on pypi](https://pypi.org/help/#apitoken) and put it in your .pypirc file.
Make sure you have installed `twine` and it is available on your PATH (`pip install twine`)
</details>

<details>
<summary>Click to see JavaScript prerequisites</summary>

## JavaScript
To release a new version you need to be registered as a Owner/Maintainer on [npmjs](https://npmjs.com/)
1. Make sure you are authenticated to `npmjs.com`. You can do that with `npm adduser`
1. Obtain an access token from npmjs
1. Create or edit the .npmrc file in your project directory or home directory (~/.npmrc).
1. Add a line with your token: //registry.npmjs.org/:_authToken=<YOUR_TOKEN_HERE>.
</details>

# Release Preparation

## Run Workflow

There is a [GitHub Actions Workflow](https://github.com/SeleniumHQ/selenium/actions/workflows/pre-release.yml) that can be manually executed to make all appropriate updates to files in preparation for a release. 

This workflow:
* Updates Rust version
* Builds and publishes Selenium Manager
* Updates CDP version
* Pins latest Selenium Manager location
* Updates Java Maven dependencies
* Updates Authors File
* Updates versions for all bindings
* Adds commit messages to changelogs
* Creates PR
* Starts Tests

## Update Change logs

The GitHub workflow adds the commits to the change logs, but these need to be manually updated for format and clarity

1. Pull the PR `gh pr checkout <PR_NUMBER>`
2. Manually edit the change log files
3. Push the changes `git push`

### Merge PR
When all tests have passed and the change logs have been updated, merge the PR. This will be the commit that gets tagged and released.

Merging the PR will now kick off an [additional workflow](https://github.com/titusfortner/selenium/actions/workflows/stage-release.yml) that will do the tagging, generate a draft Selenium Release with all assets and changes populated, and create a PR with updated API Docs.

# Build and Publish

## Minor Release 
```sh
./go all:release
```
This command:
* builds everything
* publishes everything (with prompts for permissions as applicable)
* updates nightly versions (with prompt for pushing final commit)

When everything is complete:
* review and publish the draft release - https://github.com/SeleniumHQ/selenium/releases
* merge the automatically generated API documentation Pull Request

## Patch Release
For the given language:
* Update the version: `./go <language>:version[4.14.1]`
* That auto-generates a changelog update which needs to be edited for conciseness and readability
* Commit / Push
* Tag / Push using the full name (e.g., `selenium-4.14.1-java`)
* Build and publish: `./go <language>:release`
* Update the documentation using [Update Documentation Workflow](https://github.com/SeleniumHQ/selenium/actions/workflows/update-documentation.yml). Be sure to specify the exact tag name
* Reset the version back to a nightly version:
```sh
./go <language>:version
git commit -am "updating version to nightly"
git push
```

## Java
Whether major or minor release, Java has a few extra steps.

After the [sunsetting of OSSRH for maven central publishing](https://central.sonatype.org/news/20250326_ossrh_sunset/), and in the interim, we have decided to utilise the existing OSSRH API that is also available on the new Central Portal:

https://central.sonatype.org/publish/publish-portal-ossrh-staging-api/

After executing `./go java:release`, an additional manual step is required to upload the repository from the staging area after publishing, into the new Central Portal to make it available for release.

This requires an authenticated POST request to be sent to the following URL, with your token as authentication:
https://ossrh-staging-api.central.sonatype.com/manual/upload/defaultRepository/org.seleniumhq

One option is to perform the following:
Create a base64 encoded string of your : seperated token e.g. "<mavenCentralTokenUser>:<mavenCentralTokenPassword>"
```shell
echo user:password | base64 -
```
Save the value from that to use as the Authorization Header Bearer in the POST request:

```shell
curl -iv -X POST https://ossrh-staging-api.central.sonatype.com/manual/upload/defaultRepository/org.seleniumhq -H "Authorization: Bearer <base64 token>"
```

After that, follow these steps:
  1. Go to https://central.sonatype.com/, log in
  2. Navigate to https://central.sonatype.com/publishing
  3. Look at the content and make sure all jars and signed files are there
  4. Click on "publish"
  5. Wait until the status is "published", which can take several minutes.  

## IE Driver Server

<details>
<summary>Click to see IE Driver release steps</summary>

1. Update Atoms (optional)
   * `bazel build //javascript/ie-driver:header`
   * copy `bazel-bin/javascript/ie-driver/atoms.h` to `cpp/iedriver/Generated` directory
1. Open cpp/IEDriverServer.sln in Visual Studio 2022
2. In Solution Explorer tab, right click IEDriver/Resource Files/IEDriver.rc & view code
3. Update version number in 4 places: `FILEVERSION`, `PRODUCTVERSION`, `FileVersion`, `ProductVersion`
4. In Solution Explorer tab, right click IEDriverServer/Resource Files/IEDriverServer.rc & view code
3. Update version number in 4 places: `FILEVERSION`, `PRODUCTVERSION`, `FileVersion`, `ProductVersion`
1. Solution Configurations Dropdown in toolbar at top, select `Release`, 
1. In Solution Platform Dropdown, select `x64` & in Build menu, select `Build Solution`
1. In Solution Platform Dropdown, select `x86` & in Build menu, select `Build Solution`
1. In build/cpp/x64/Release/IEDriverServer.exe compress file as `IEDriverServer_x64_x.y.z.zip` & upload it to Github Release
1. In build/cpp/Win32/Release/IEDriverServer.exe compress file as `IEDriverServer_Win32_x.y.z.zip` & upload it to Github Release
</details>

# Selenium Documentation Repo

## Examples updates

* Update versions (either)
  * Review [Renovate's](https://github.com/SeleniumHQ/seleniumhq.github.io/issues/1617) PRs (preferred).
  * Do it immediately: `./scripts/update-versions.sh ${SE_VERSION}`
* Add new examples — is there anything new in this version that needs example code?
* **Review / Commit / Push**
* Make sure everything is passing — https://github.com/SeleniumHQ/seleniumhq.github.io/actions

## Website updates
* Update versions and start a blog — `./scripts/release-updates.sh ${SE_VERSION}`
* Update the newly created blog post as necessary
* Copy the GitHub user information in the console to the correct places in a blog post
* Make sure dates are properly updated in `selenium-clients-and-webdriver-bindings.html`
* **Review / Commit / Push**

# Social Media
* Twitter
* LinkedIn
* Mastodon
* BlueSky
* Threads