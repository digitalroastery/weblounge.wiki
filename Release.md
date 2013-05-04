Whenever the creation of a new release of Weblounge is due, this is the recipe to get it done properly.

## Start the vote
Propose a vote on the committers list, including the closed issues and the issues left:

```
To: "Weblounge Committers List" <weblounge-committers@googlegroups.com>
Subject: [VOTE] Release Weblounge version X.Y

I am hereby proposing to cut the release X.Y from the release branch, tag Z.

We solved N issues in this release:
https://github.com/entwinemedia/weblounge/issues?milestone=3&page=1&state=closed

These issues are still outstanding:
https://github.com/entwinemedia/weblounge/issues?milestone=3&page=1&state=open

Please vote to approve this release:

[ ] +1 Approve the release
[ ] -1 Veto the release (please provide specific comments)

This vote will be open for 72 hours.
```

## Create a production build of the editor

If code in the editor, which is located in `/modules/weblounge-ui` has been changed since the last release, a production build needs to be created, which is easily done by following theses steps:

    cd /modules/weblounge-ui/src/main/resources
    ./js steal/buildjs editor/editor.html

This command will take a while and eventually end with the lines

    STYLE BUNDLE > editor/production.css
    Nice! Compressed: 23.2%  Before: 78.1 kb  After: 60.0 kb

After committing these changes, the editor now contains an identical development and production version.

## Prepare the release

As part of the release, Maven will do a checkout of the current code from the repository, which implicates that the repository needs to be reflecting the latest changes.

    git checkout develop
    git push

Maven has two phases when it comes to creating a release, and we start with the `prepare` phase. To make sure that all relevant maven modules get released, a special `release` profile has been created.

    mvn -Prelease release:prepare
    
During this process, Maven will ask a few questions regarding version numbers of the release and the new snapshot. Most of these questions can simply be acknowledged.

    What is the release version for "Weblounge"? <release version>: <enter>
    What is SCM release tag or label for "Weblounge"? weblounge-base-<release version>: <release version>

Maven will take some time to first run all unit tests and then create the bild artifacts, ending with the well-known maven success report:

    [INFO] ------------------------------------------------------------------------
    [INFO] Reactor Summary:
    [INFO] 
    [INFO] Weblounge ......................................... SUCCESS [2:42.857s]
    [INFO] Weblounge Common API .............................. SKIPPED
    ....
    [INFO] Weblounge Workbench ............................... SKIPPED
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time: 2:44.467s
    [INFO] Finished at: Sat Jun 02 10:44:09 CEST 2012
    [INFO] Final Memory: 13M/265M
    [INFO] ------------------------------------------------------------------------

## Perform the release

Maven has done its due diligence of making sure the project is in a releasable state, and everything is set to perform the release. 

**Note:** this step can only be performed by users that have the rights to release to the [Entwine Maven repository](http://maven.entwinemedia.com).

    mvn -Prelease release:perform

This will again take a while, and Maven will upload all release artifacts to the Maven repository as well as creating two commits, one tagged with the relase version and poms adjusted to the release version, and another one preparing for ongoing development with the POMs adjusted to the new snapshot versions.

For some reason, the Maven release plugin will revert the changes it made to the POM versions, meaning that after the commit with the release tag on it, there will be another one that reads "rollback changes from release preparation". That commit is not needed, so before the changes are pushed, it needs to be rolled back:

    git reset --hard HEAD^

The latest commit should now be the one with the release tag on it.

## Merge the release branch to master

Now that the release has been performed and the Maven repository is up to date, the develop branch branch needs to be merged to the release branch as well as the master branch because this is where users are looking for the latest and greatest.

Weblounge uses one branch for a series of releases that are belonging to the same major version. For example, a release `3.1.4` will be released on the `3.1.x` branch:

    git checkout r/<release branch>
    git merge develop
    git push orgin r/<release branch>

Then merge through to master:

    git checkout master
    git merge r/<release branch>
    git push origin master

## Switch develop to the new version

The development branch can now be switched to the new SNAPSHOT version:

    git checkout develop
    mvn versions:set -Prelease -DnewVersion=<new version>-SNAPSHOT -DgenerateBackupPoms=false
    git commit -m "Switched develop to upcoming release <new version>"

Which means that now we are also ready to push the current development branch:

    git push origin develop

## Close the milestone and move remaining issues

Move remaining open tickets from the just released milestone to the next one.

## Create and upload the binary release

Create a zip file of the current release and upload it to downloads.entwinemedia.com/weblounge/weblounge-<release version>.zip. Then update the [download section ](/entwinemedia/weblounge/wiki#download) on the [project home page](Home) with the new link.

## Inform the community

The release has been performed, now it's time to inform the community by sending an e-mail announcing the release and containing detailed release notes to the following mailing lists:

* [weblounge-committers@googlegroups.com](https://groups.google.com/forum/#!forum/weblounge-committers)
* [weblounge-dev@googlegroups.com](https://groups.google.com/forum/#!forum/weblounge-dev)
* [weblounge-users@googlegroups.com](https://groups.google.com/forum/#!forum/weblounge-users)
* [weblounge-announce@googlegroups.com](https://groups.google.com/forum/#!forum/weblounge-announce)

The following text should be used as the template for the announcement:

```
To: "Weblounge Announce List" <weblounge-announce@googlegroups.com>
Subject: [ANN] Weblounge version X.Y released

The Weblounge team is pleased to announce the release of Weblounge version X.Y.

These features have been implemented and made it into the release (see the full list at [1]):

  -  short description of each implemented feature.

The following bugs and problems have been resolved (see the full list at [2]):

  -  short description of each resolved issue.

The release is available from the Maven repository at http://maven.entwinemedia.com:

  <dependency>
      <groupId>ch.entwine.weblounge</groupId>
      <artifactId>weblounge-xyz</artifactId>
      <version>X.Y</version>
  </dependency>

A binary download is available from [3].

Upgrade notes:

  In order to upgrade from previous releases, a reindex of the sites is required.

A big thank you to the committers and contributors for all your work! This could not have happened without you and I'm glad we were able to work together and get this release out.

<Your Name>

[1]  https://github.com/entwinemedia/weblounge/issues?milestone=3&page=1&state=closed&labels=enhancement
[2]  https://github.com/entwinemedia/weblounge/issues?milestone=3&page=1&state=closed&labels=bug
[3]  http://downloads.entwinemedia.com/weblounge/weblounge-X.Y.Z.zip
```

Last but not least, the [Roadmap](Home) section of the project's front page needs to be updated to reflect the latest release.