## Open a branch in VS Code
If you are working on a issue, you'll work on your own branch. It's like your own copy of the codebase. You can read [here](https://github.com/Mijn-Rooster/mijnrooster/wiki/Development:-projects-and-issues#working-on-your-issueticket) how to create a new branch for your issue. After you created your branch. Go to VS Code and select your branch by clicking on the branch name in the bottom left corner. Then select the branch that has the same name/number as your issue. 

![image](https://github.com/user-attachments/assets/3bb5fad6-9688-4d23-84a2-26fdc99cfb09)


## Keep up to date!
When you’re developing, it’s crucial to stay up-to-date with the code pushed to the main branch. This ensures that your work is compatible with the latest changes and helps avoid merge conflicts later on.

Make sure you are on your 'working' branch. Click on the Source Control icon in the Activity Bar on the side of VS Code. Click on the three dots (ellipsis) in the Source Control view and select `Fetch` to get the latest changes from the remote repository. After fetching, click on the same ellipsis and select `Pull` to update your local branch with the latest changes from the main branch. 

![image](https://github.com/user-attachments/assets/f5b4a460-32e4-4070-8101-70d9f06ca52f)

### Sync with 'main' branch
When someone else pushed code to 'main'. You 
![image](https://github.com/user-attachments/assets/e2f1b157-ef20-48e3-b716-0e41b1f25c6b)



## Commit to your branch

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