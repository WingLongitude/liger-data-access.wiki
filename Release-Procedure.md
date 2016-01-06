Procedure to release new version of liger-data-access artifact

_Procedure still in testing/learning_

You must have your Bintray API key in your Maven `settings.xml ` file:
```
<server>
    <id>bintray-winglongitude-maven</id>
    <username>youruser</username>
    <password>**********</password>
</server>
```
For more information see [Bintray documentation](https://bintray.com/version/buildSettings?versionPath=%2Fwinglongitude%2Fmaven%2Fliger-data-access%2F2.16.1)

## Checklist
* Ensure everybody has committed their files targeted to be included in this release
* Ensure database migration scripts are up-to-date (if required)
* Update RELEASE_NOTE.md
* Make sure you can push to GitHub [without entering your password](https://help.github.com/articles/set-up-git/#next-steps-authenticating-with-github-from-git).
* Set up a SSH key for [remote access to/from github](https://help.github.com/articles/generating-ssh-keys/)
* Have an account on Bintray.com, be associated to the WingLongitude repository, and verify your github account on Bintray.

## Procedure
1. Checkout 'master' branch
1. Merge 'dev' branch into 'master'
1. Push to GitHub
1. Login to bintray.com and go to https://bintray.com/winglongitude/maven/liger-data-access/
1. Click '+ New Version' and fill the information
1. From command-line in 'liger-data-access' root:
```bash
mvn -Prelease clean install
mvn release:prepare
mvn release:perform
```

## Prepare for next development iteration
The Maven release-plugin will update the version in the `pom.xml` file on 'master'. We need to merge it back to our 'dev' branch.

1. Checkout 'dev' branch
1. Merge 'master' branch into 'dev'
1. Push to GitHub