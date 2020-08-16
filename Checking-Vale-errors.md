# Steps to take to check the Vale errors

1. Go to GitHub tab Code
1. Select the correct branch
1. Check in the last commit line if there is an error
   ![Red cross](./images/check-for-errors.png) indicates errors
1. Click on the red cross, a menu will open
   ![menu](./images/action-menu.png)
   Click on the 'Details' link to the right of the entry with the red cross
1. Check the error list for any errors
   ![error list](./images/error-list.png)
   The topmost error is the last error found by Vale
1. Fix the errors manually by either correcting typos or by adding correctly spelled words to the `.github/styles/vocab.txt` file
1. If the `vocab.txt` file is updated, please sort the entries so the differences stand out more clearly in the commit. It also helps in finding out if there are 'almost duplicates' which may make you reconsider using the other word.
1. Commit and push the changes.
1. Check if the red cross has now become a green tickmark.
