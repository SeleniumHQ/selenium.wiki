# Release criteria
While Selenium code is tied to Chrome versions, the goal is to release a minor version of Selenium between Early Stable and Stable release dates as specified in [Chromium Release Schedule](https://chromiumdash.appspot.com/schedule)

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
3. Install GnuPG. Detailed instructions can be seen [here](https://central.sonatype.org/publish/requirements/gpg/). Follow the section that mentions how to distribute GnuPG public key. GitHub also has good [instructions](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key) to generate a key.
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
Many things in Selenium need to be updated periodically and a minor release is a good time to do that. Besides, the timing of 
the release is likely to coincide with browser version updates.

## Selenium Manager
Because Selenium Manager is not built by Bazel, it requires an extra step. Call this:
```shell
./go rust:version
```
Then fix up the changelog files and commit to trunk. This will kick off a GitHubActions build that will result in a new artifact with the correct version getting added to [Selenium Manager Artifacts](https://github.com/SeleniumHQ/selenium_manager_artifacts/releases)
Make sure the new artifact is added before proceeding.

## Everything else

```shell
./go all:prepare
```

This one command updates:
* CDP version
* Pinned browser and driver locations
* Pinned Selenium Manager locations
* Java Maven dependencies
* Authors File
* Copyright notices

*For updating CDP & pinning browsers with Early stable release, pass in "Beta"*
```shell
./go all:prepare["Beta"]
```

**Review / Commit / Push / PR / Passing CI / Merge**

# Version updates
```shell
./go all:version
```
If no value is given, it will bump each version to the next minor release version as applicable (including removing the nightly/snapshot tag if necessary).

This can be run for each language as a patch release as well:
```shell
./go "rb:version[4.16.1]"
```

Updating version automatically adds commit messages to applicable change log, which need to be manually edited.

**Review / Commit / Push**

# Build and Publish

## Minor Release 
```sh
./go all:release
```
This command:
* creates release tag and pushes it
* builds everything
* publishes everything
* creates release notes for GitHub release
* updates API docs (with prompts)
* updates nightly versions (with prompts)

## Patch Release
For the given language:
```sh
./go <language>:release
```
This command only does the building and publishing, so need to also:
```sh
git tag selenium-${SE_VERSION}
git push origin selenium-${SE_VERSION}
./go <language>:docs
```
and if the release is of a language with nightly versions, just run the versions command again, it will set to nightly by default:
```sh
./go <language>:version
git commit -am "updating versions to nightly"
git push
```

## Java
Whether major or minor release, Java has a few extra steps:
  1. Go to http://oss.sonatype.org, log in
  2. Navigate to https://oss.sonatype.org/#stagingRepositories
  3. Look in content and make sure all jars and signed files are there
  4. Close staging repository with message
  5. Wait for checks and click "release" button; if the "Release" button is not enabled, this means that the checks for the repo are still running, you can click on the activity tab to see what activities are pending. This normally takes a few minutes. 

![image](https://user-images.githubusercontent.com/5992658/171149416-2b66b1bb-58a2-4626-92ad-d4e516d46a5f.png).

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

# Create a GitHub release

**Skip this section if you are doing a patch release**

* Create a new release https://github.com/SeleniumHQ/selenium/releases/new
* Use the recently created tag
* Set the title to be whatever the release is.
* Add artifacts from `/build/dist` to GitHub Release and publish
* Copy contents from the markdown file in `build/dist` to the release description
* Now publish the release.

# Selenium Documentation Repo

## Examples updates

* Update verions — `./scripts/update-versions.sh ${SE_VERSION}`
* Add new examples — is there anything new in this version that needs example code?
* **Review / Commit / Push**
* Make sure everything is passing — https://github.com/SeleniumHQ/seleniumhq.github.io/actions

## Website updates
* Update versions and start blog — `./scripts/release-updates.sh ${SE_VERSION}`
* Update the newly created blog post as necessary
* Copy the github user information in console to correct places in blog post
* Make sure dates are properly updated in `selenium-clients-and-webdriver-bindings.html`
* **Review / Commit / Push**

# Social Media
* Twitter
* LinkedIn
* Mastodon
* BlueSky
* Threads