Procedure to release new version of liger-data-access artifact

_Procedure still in testing/learning_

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
1. Then, you must 'promote' artifacts on bintray.com to make them public