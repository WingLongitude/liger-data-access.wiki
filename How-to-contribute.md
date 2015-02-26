WingLongitude code conventions
===========================

To avoid differences in formatting and such, we established some code conventions that allow us to provide some guidance to grant uniformity to the code produced in community.

# Java

## Cheat sheet
 * File encoding is UTF-8
 * Indentation is one Tab
 * Blocks are using "Egyptian brackets" style

```java
public class Example {
    private String var;
    
    public Example(String initVar){
        if(var != null){
            var = initVar;
        }
        else {
            var = "empty";
        }
    }
}
```
For everything not covered by the cheat sheet, please refer to [Google Java Style] (https://google-styleguide.googlecode.com/svn/trunk/javaguide.html).

## Eclipse
If you are using [Eclipse IDE](http://www.eclipse.org/), you can download and use our [Formatter profile](https://raw.githubusercontent.com/Canadensys/canadensys-code-conventions/master/java/eclipse/canadensys-code-format.xml).To import it in your project go to `Project/Properties/Java Code Style/Formatter` and check 'Enable project specific settings'. Then, you can import the XML file and set it as active profile.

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

_Any comments and/or ideas are welcome._