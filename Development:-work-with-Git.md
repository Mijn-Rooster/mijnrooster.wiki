## Open a branch in VS Code
If you are working on a issue, you'll work on your own branch. It's like your own copy of the codebase. You can read [here](https://github.com/Mijn-Rooster/mijnrooster/wiki/Development:-projects-and-issues#working-on-your-issueticket) how to create a new branch for your issue. After you created your branch. Go to VS Code and select your branch by clicking on the branch name in the bottom left corner. Then select the branch that has the same name/number as your issue. 

![image](https://github.com/user-attachments/assets/3bb5fad6-9688-4d23-84a2-26fdc99cfb09)

## Keep up to date!
When you’re developing, it’s crucial to stay up-to-date with the code pushed to the main branch. This ensures that your work is compatible with the latest changes and helps avoid merge conflicts later on.

Make sure you are on your 'working' branch. Click on the Source Control icon in the Activity Bar on the side of VS Code. Click on the three dots (ellipsis) in the Source Control view and select `Fetch` to get the latest changes from the remote repository. After fetching, click on the same ellipsis and select `Pull` to update your local branch with the latest changes from the main branch. 

![image](https://github.com/user-attachments/assets/f5b4a460-32e4-4070-8101-70d9f06ca52f)

### Sync with 'main' branch
When someone else pushed code to 'main' and you are working on your own code. Make sure to keep your code in sync with the other code so that there are no conflicts. An example of a branch that is out of sync you can see here:

![image](https://github.com/user-attachments/assets/e2f1b157-ef20-48e3-b716-0e41b1f25c6b)

To get back in sync, go to `...` > `Branch` > `Merge...`

![image](https://github.com/user-attachments/assets/c852656a-22b7-4323-bfc8-c78c3e92bca6)

Then select the main branch from GitHub (remote)

![image](https://github.com/user-attachments/assets/f767b9ac-ac12-44a2-ac05-9880f963bfe2)

Your branch is up to date! Some times it will happen that there are conflicts. VS Code will give you a list of files that are in conflict. Most of the conflicts are easy fixable, but sometimes it's harder to fix due to new file structure for example. 

![image](https://github.com/user-attachments/assets/7f9f3492-2f09-4069-9663-cb798c58ee72)

Make sure to sync your local branch with GitHub!

![image](https://github.com/user-attachments/assets/66acf253-ed05-4185-aee9-f0889392ae48)

## Commit to your branch

When you are working on your code, and you have something working it is nice to have a back-up so that you can always turn back to your old code when developing. If you want to add your changed files to your branch and to GitHub, go to `Source Control` and give your commit a good title that indicates what you have done. Than hit the `Commit` button.

![image](https://github.com/user-attachments/assets/29f17fc8-42a6-497f-b55b-1bd623fd43d1)

Make sure to also sync your local branch with GitHub!

![image](https://github.com/user-attachments/assets/66acf253-ed05-4185-aee9-f0889392ae48)

## Create a Pull Request
When you are done with your issue, you can create a Pull Request (PR for short) to merge it into the 'main' code to make it available for others.
To create a PR, go to the `Pull Request` page and click on `New pull request`.

![image](https://github.com/user-attachments/assets/7f0bd506-0a92-431e-8e5f-4ef6fd85bf8c)

Choose the branch/issue you are working on from the `compare` dropdown or the `Example comparisons`.

![image](https://github.com/user-attachments/assets/8f81a01b-7753-4c8e-9e3c-12eb77ae3f12)

Check if the branch is able to merge and if there are no conflicts with new code from others.
If not, click on `Create pull request`. Be sure that you have committed and pushed all your code to GitHub!

![image](https://github.com/user-attachments/assets/0c8f8b69-8a3d-4d7f-8deb-11231b77fbd9)

You can add a simple description of what you did. Make sure that you add a reviewer that will approve your code!
The reviewer checks the code that is written and tests it.

![image](https://github.com/user-attachments/assets/ba4b5a8e-d307-4682-ad07-6c1b4d0cb705)

When the PR is approved, your code will be merged into the main branch and your branch will be deleted

## More information

You can find more information about Git and Source control in VS Code on https://code.visualstudio.com/docs/sourcecontrol/overview, https://ohshitgit.com/ or https://gitcheatsheet.org/