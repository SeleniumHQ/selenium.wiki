

# Release criteria

The release manager needs to evaluate if the codebase is ready for release. This normally involves some subjective judgements. A few things can be noted:

  * `go test_selenium` should pass
  * chromedriver is not part of the project. While test failures are /interesting/, they are normally not blocking. Running tests without chromedriver on your path simplifies things a bit.

Known issues can be added to the release notes.

# For Everything

  1. Gather feedback from other developers about the release: Define a time for the release, ask for release blockers and provide additional details that will help developers participate in the release process. This should be emailed to  'selenium-developers' though working on IRC alone is just fine.
  1. Bump the revision numbers at the top of the Rakefile and SELENIUM_VERSION
  1. Bump the revision number in javascript/firefox-driver/extension/install.rdf
  1. Commit version number bump.
  1. To find out the revision of the last release: `git log --tags --simplify-by-decoration --pretty="format:%ci %d %h" | sort | tail -1 | awk '{print $NF}'`. This will give you the abbreviated hashcode for the last revision.

# For Java

  1. Prerequisite 1: Make sure GnuPG is installed. Detailed instructions can be seen [here](https://central.sonatype.org/publish/requirements/gpg/). Follow the section that mentions how to distribute GnuPG public key.
  1. Prerequisite 2: Make sure your `~/.m2/settings.xml` contains the following lines in the `<servers>` section:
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
    </server>
```
  1. Prerequisite 3: Make sure you can build Selenium
  1. Update the Java CHANGELOG under `java/CHANGELOG`. Do this by finding the revision number of the last release and running `git log oldRev..HEAD >> java/CHANGELOG`. You'll then need to edit the file by hand.
  1. Add a git tag: `git tag selenium-3.<REVISION> hash` where "hash" refers to the revision to tag. This creates a lightweight tag, so there's no need to add a log message. You'll need to push that change to the origin repo with `git push origin --tags`
  1. Run `./go clean release-java` (this will build and upload everything to sonatype.org and generate the files to upload to GitHub releases)
  1. Update the api docs. See [Update API Docs for Java and python](#update-api-docs-for-java-and-python)
  1. Update the SeHQ downloads page with updated links, release numbers and dates
  1. Go to http://oss.sonatype.org, log in, close the staging repository.
  1. Test the artifacts, these are the _real_ files you will be irreversibly promoting to central. You can do this easily by cloning the repo at https://github.com/SeleniumHQ/selenium-maven-release-test and following the instructions there. (Once the staging repository has been closed you get the url to the repository by clicking on the repository. This url can be added to your project pom to test if you want to test using a different project. Remember that you may need to delete the artifacts in your local repository to make sure you re-download the staged artifacts).
  1. Promote that staged release in nexus (or drop it).
  1. Make sure any other manual hacks you did are documented in step 5 or committed back on trunk.
  1. Once the artifacts finally hit central (please wait till they are actually there), update the maven downloads page on SeHQ. If you can't wait don't update the page, someone will notice and update it.


# For .NET

  1. Verify the build number is correct in dotnet/build.desc
  1. Verify the build number is correct in the AssemblyVersion and AssemblyFileVersion attributes in the AssemblyInfo.cs file of each of the following projects:
    * Selenium.Core
    * Selenium.WebDriverBackedSelenium
    * WebDriver
    * WebDriver.Support
  1. Run `go clean //dotnet:release`. Note that this will require you to have the [.NET documentation generation tools](http://shfb.codeplex.com) installed.
  1. Upload the selenium-dotnet-xx.zip file from build/dotnet to the downloads page.
  1. Update the SeHQ downloads page with updated links, release numbers and dates

# For Ruby

**To release a new gem you will need to be registered as a gem owner on [rubygems.org](https://rubygems.org).**
1. Bump the version number in https://github.com/SeleniumHQ/selenium/blob/trunk/rb/lib/selenium/webdriver/version.rb
1. Update https://github.com/SeleniumHQ/selenium/blob/trunk/rb/CHANGES with a summary of changes since the last release.
1. Run: `bazel build //rb:selenium-webdriver`
1. Run: `gem push bazel-bin/rb/selenium-webdriver.gem`
1. Update the downloads page with updated links, release numbers and dates — https://github.com/SeleniumHQ/seleniumhq.github.io/blob/dev/website_and_docs/layouts/partials/selenium-clients-and-webdriver-bindings.html

# For Python
**To release a new version you need to be registered as a Owner/Maintener on pypi.python.org**
1. Bump the version numbers
    * in setup.py
    * in py/README
    * in py/selenium/init.py
    * in py/selenium/webdriver/init.py
    * in py/docs/source/index.rst
1. check that in.
1. `./go py_release` ~ have your credentials stored in ~/.pypirc
1. Bump the version number to the next version with dev e.g. 2.(n+1).0 and commit changes
1. Update the SeHQ downloads page with updated links, release numbers and dates
1. See [Update API Docs for Java and python](#update-api-docs-for-java-and-python)

# Update API Docs for Java and python

  1. from the root of the repo run: `./generate_api_docs.sh`

# Areas to Improve

  * We should really automate the version number bumps.