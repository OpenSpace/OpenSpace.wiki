This page is a DRAFT.   This statement will be removed when the page is more complete.
***
This page is a guide to the general process of fixing a bug in OpenSpace.   The procedures described here are a general outline of how it should work, but you can vary it if needed.

The main steps are:

1.  Check out a new branch
1.  Edit the appropriate files to fix the bug
1.  Push the branch to the github repository
1.   Test building the code on Jenkins for all 3 platforms
1.   Test running the application on all 3 platforms
1.   Submit a pull request

# 1. Check out a new branch
Your work on fixing the bug should be separated from other work on the code, so you'll want to create a separate branch in git.   The easiest way to do this is to create the branch on your local repository, where you are doing development work, and then you'll later push that to the remote repo on github.

You should start from an existing branch which has the bug and to which your new branch will eventually be merged.   The most common case will be the 'develop' branch.  You should fix bugs in the 'master' branch unless they are serious enough to cripple the running application made from that branch.   Instead, fix the bug in the 'develop' branch and your fix will then go into the next 'master' branch when it's released.

If you are fixing a bug which is in the issue list then name your branch after the issue.   For this example the new branch will be called 'issue173'.   The git commands to create the new branch are

`git checkout develop`                  (start from the `develop` branch)  
`git pull`                              (make sure it's the latest version from github)  
`git checkout -b issue173 develop`      (creates a new branch based on develop)


# 2. Edit files and fix the bug
This is the part you have to do on your own.  Be sure to test your fix as much as you can to be sure it's really fixed.   Don't do too much, just deal with one issue at a time.

# 3. Push the branch to the github repo
Once you think you have everything fixed you want to push your new local branch to the remote github repo.

`git push -u origin issue173`



