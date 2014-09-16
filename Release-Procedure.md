Procedure to release new version of liger-data-access artifact

_Procedure still in testing/learning_

## Checklist
* Ensure everybody has committed their files targeted to be included in this release
* Ensure database migration scripts are up-to-date (if required)
* Ensure HISTORY.md is up-to-date with human readable information on the new release

## Procedure
1. Checkout 'master' branch
1. Merge 'dev' branch into 'master'
1. Push to GitHub
1. Login to bintray.com and go to https://bintray.com/winglongitude/maven/liger-data-access/
1. Click '+ New Version'
1. From command-line in 'liger-data-access' root:
```bash
mvn release:prepare
mvn release:perform
```
Then, you must 'promote' artifacts on [bintray.com](https://bintray.com/winglongitude/maven/liger-data-access/) to make them public.

## Prepare for next development iteration
The Maven release-plugin will update the version in the `pom.xml` file on 'master'. We need to merge it back to our 'dev' branch.

1. Checkout 'dev' branch
1. Merge 'master' branch into 'dev'
1. Push to GitHub