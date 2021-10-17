| Summary of Steps                          |
| ------------------------------------------|
| 1. Updating your local installation       |
| 2. Creating a change                      |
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

 



