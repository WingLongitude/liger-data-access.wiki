# How Canadensys is creating its Pull Request?

This page explains how we bring _some_ changes made in [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access) to this community project. Since we only want to bring the changes that are not Canadensys specific to the community project we need to _cherry pick_ the commits we want to send back.

**All command are run from the Canadensys local repository**
## Add a remote repository pointing to liger-data-access
```bash
git remote add liger-origin git@github.com:WingLongitude/liger-data-access.git
```

## Checkout the most recent version of the `dev` branch
```bash
git checkout -b mynewcontribution liger-origin/dev
git cherry-pick <SHA hash of commit 1>
git cherry-pick <SHA hash of commit 2>
git push origin mynewcontribution
```
Here, we have isolated the commits we want to share in a branch named _mynewcontribution_. We will simply use that branch to vcerate a Pull Request to the liger-data-access project.