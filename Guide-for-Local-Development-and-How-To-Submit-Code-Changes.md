| Summary of Steps                          |
| ------------------------------------------|
| 1. Updating your local installation       |
| 2. Making Code Changes                      |
| 3. Submitting your change for review in a pull request |

## Updating your local installation
1. It is recommended to update your local code if you have not worked on the MBOne backend code for more than a day.  To update your local code:

   ```
   git checkout master
   git fetch upstream
   git rebase upstream/master
   ```

2. Update any node packages by running

   `npm i`

3. Start running the MBO server by running

   `npm run start`

   and test that the server is running properly after updating.

4. If you have a branch you have been making changes already:
   1. Checkout the branch you are working with

      `git checkout <your-branch-name>`

   2. Examine the difference between your branch and the master branch:

      `git diff upstream/master`

      If you see any difference that is not from changes you made to your branch yourself, decide whether you want to bring the changes to your branch 
      now or later.  If you want to apply the changes now:

      ```
      git fetch upstream
      git merge upstream/master
      ```

      Fix any merge conflicts (if any).

## Making Code Changes
Before making any change, first create a new branch:

```
git fetch upstream
git branch -b <your-new-branch-name> upstream/master

```

After this, a new branch of the name of your choosing will be created and you should now be in your new branch and can start coding.

## Submitting your change for review in a pull request
1. Commit any uncommitted changes.

   ```
   git add .
   git commit . (or git commit -m “your-commit-message” .)
   ```

2. Merge the latest changes from upstream/master into your branch

   ```
   git fetch upstream
   git merge upstream/master
   ```

3. Push your commits to your fork of MBOne-Backend in github.

   ```
   git push origin <your-branch-name>
   ```

4. Create a pull request (PR) by going to
   https://github.com/<YourUsername>/habitica
   and follow the instructions in this github article [Creating a pull request](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request).

It will take time for us to review your code changes.  We might suggest code changes after review, in which case we’ll wait for you to make the changes to your pull request before we review the code again.

## Making changes to your pull request
1. git checkout <your-branch-name>
2. git fetch upstream
3. git merge upstream/master
4. Make the code changes.
5. git add .
6. git commit . (or git commit -m “your-commit-message” .)
7. git push origin <your-branch-name>
8. Add a comment to the existing PR describing what changes you have made in your recent push.




