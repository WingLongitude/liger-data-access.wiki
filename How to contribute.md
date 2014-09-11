_Any comments and/or ideas are welcomed._

# Project Structure
This project is a fork from the Canadenys project [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access). People can contribute to this project by using the GitHub Pull Requests.

# Bidirectional link with canadensys-data-access
The particularity of this project its bidirectional link with the canadensys-data-access project. They will share some but not all commits. This approach is subject to change.

# How Canadensys is creating its Pull Request?
Since we only want to bring back the changes that are not Canadensys specific to the community project we need to _cherry pick_ the commits we want.

**All command are run from the Canadensys local repository**
## Add a remote repository pointing to liger-data-access
```bash
git remote add liger-origin git@github.com:WingLongitude/liger-data-access.git
git remote update
```

## Checkout the most recent version of the `dev` branch
```bash
git checkout -b mynewcontribution liger-origin/dev
git cherry-pick <SHA hash of commit 1>
git cherry-pick <SHA hash of commit 2>
git push origin mynewcontribution
```
Here, we have isolated the commits we want to share in a branch named _mynewcontribution_. We will simply use that branch to create a Pull Request to the liger-data-access project.