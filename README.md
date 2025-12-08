
## 1. Cloning the Repository

### Command
git clone https://github.com/abhinayapogiri/cloud-kitchen-git-playground.git
cd cloud-kitchen-git-playground

When I used it: At the very beginning, to get the project onto my local machine.

How it works:

git clone <url> downloads the full repository (history + files).

cd ... moves into the project folder.

Why I used it: To create a local copy of the GitHub repository so I can edit files, create branches, and push changes.

## 2. Checking Git Configuration
### Command

git config --list
When I used it: After cloning, to see which user and settings are being used.

How it works: Shows all Git configuration values (user name, email, default branch, remotes, etc.).

Why I used it: To confirm that:

user.name is abhinayapogiri

user.email is abhi2611004@gmail.com

Remote origin and branch settings are correct.

### 3. Staging and Committing Changes
## Commands

git add .

git commit -m "Updated README for branch practice"
(and later)


How they work:

git add . stages all modified/created files for commit.

git commit -m "message" creates a snapshot with a message describing the changes.

Why I used them:
To save my changes in the local repository with clear messages so I can push them to GitHub later.

### 4. Changing the Remote Repository (History Restore Step)
Initially, the remote was pointing to a different user’s repo. I changed it to my own GitHub repository.

### git push origin --delete master
Commands

git remote remove origin
git remote add origin https://github.com/abhinayapogiri/cloud-kitchen-git-playground.git
git push -u origin main
When I used them: After checking config and realizing I wanted the repo to push to my GitHub account.

How they work:

git remote remove origin removes the existing origin remote.

git remote add origin <url> adds a new remote named origin pointing to my repository.

git push -u origin main pushes the main branch to GitHub and sets tracking between main and origin/main.

Why I used them:

To “restore” and connect my local history to my own GitHub repo.

So future git push / git pull works with my repository.

# 5. Creating and Fixing Feature Branches
     5.1. Creating a Simple Feature Branch

git branch feature
git branch

git branch feature creates a branch named feature.

git branch lists all local branches.

5.2. Pushing the Feature Branch to GitHub

git push -u origin feature/git-practice


How it works:

Pushes the new branch to GitHub.


Why I used it:

To have the feature branch available on GitHub.

6. Creating and Deleting the master Branch
6.1. Creating a master Branch and Pushing It

git checkout -b master
git push -u origin master

How they work:

git checkout -b master creates and switches to master.

git push -u origin master pushes the branch to GitHub and sets tracking.

Why I used them:

To practice creating another branch and pushing it.

To make different README changes on master vs main.

6.2. Deleting the master Branch Locally
At first, deletion failed because I was on the master branch:

git branch -D master
# error: cannot delete branch 'master' used by worktree ...
So I switched to main first and then deleted:
git checkout main
git branch -D master
git branch

How they work:

git checkout main switches to main so master is no longer the active branch.

git branch -D master force deletes the master branch locally.

git branch confirms only main and feature/git-practice remain.

7. Updating README on main and Pushing
git checkout main
git add .
git commit -m "Updated README in main branch"
git push -u origin main

How they work:
git checkout main ensures I’m on the correct branch.
git add . stages the updated README.
git commit -m ... saves the change locally.
git push -u origin main uploads the commit to GitHub.
Why I used them:
To make sure the main branch on GitHub has the latest README changes.
To complete the practice flow: edit → commit → push.
