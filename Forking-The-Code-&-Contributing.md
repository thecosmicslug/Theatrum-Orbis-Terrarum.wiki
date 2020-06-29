First off, I run Linux for my work - So if you want windows-friendly equivalent tools & methods you'll have to work that out for yourself.

**Forking the Project:**

First you will need a GitHub account logged-in, 
at the top-right corner of the Theatrum-Orbis-Terrarum page, click Fork. 

Now clone your fork locally & keep it sync.
> `git clone https://github.com/YourUserNameHere/Theatrum-Orbis-Terrarum.git`

> `cd Theatrum-Orbis-Terrarum`

> `git remote add upstream https://github.com/thecosmicslug/Theatrum-Orbis-Terrarum.git`

> `git fetch upstream`

Now you can make your changes to the code, while keeping all other parts of the code in-sync with the original repo if you issue the fetch command again.

If you can fix an issue with the mod, or make an improvement then first create a local branch on your fork with:
> `git checkout -b myfix_branch`

Now you can make all needed changes to the code, editing/removing/adding files etc..

Once ready to update your local fork you would issue:
> `git add .`

> `git commit`
Entering a brief description of the fix/improvement is helpful to track changes here.


Then push your branch to GitHub as well,  notice origin means your GitHub fork and the branch we just made changes to.
> `git push origin myfix_branch`

Now you can send it back to the project like this:
> `git push upstream myfix_branch`
