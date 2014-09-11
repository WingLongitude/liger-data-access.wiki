# How to Canadensys is creating Pull Request?

This page explain how we bring _some_ changes made in [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access) to this community project. Since we only want to bring the changes that are not Canadensys specific to the community project we need to _cherry pick_ the commits we want to send back.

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