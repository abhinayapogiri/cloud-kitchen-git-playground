
## 1. Cloning the Repository

### Command
git clone https://github.com/Hrushikeshpalagiri/cloud-kitchen-git-playground.git
cd cloud-kitchen-git-playground
## 2. Checking Git Configuration
### Command

git config --list
user.name is abhinayapogiri
user.email is abhi2611004@gmail.com
Remote origin and branch settings are correct.

### 3. Staging and Committing Changes
## Commands
git add .
git commit -m "Updated README for branch practice"
(and later)
### 4. Changing the Remote Repository 
Initially, the remote was pointing to a different user’s repo. I changed it to my own GitHub repository.
## Commands
git remote remove origin
git remote add origin https://github.com/abhinayapogiri/cloud-kitchen-git-playground.git
git push -u origin main
When I used them: After checking config and realizing I wanted the repo to push to my GitHub account.

How they work:
git remote remove origin removes the existing origin remote.
git remote add origin <url> adds a new remote named origin pointing to my repository.
git push -u origin main pushes the main branch to GitHub and sets tracking between main and origin/main.
# 5. Creating and Fixing Feature Branches
     5.1. Creating a Simple Feature Branch

git branch feature
git branch

git branch feature creates a branch named feature.

git branch lists all local branches.

5.2. Pushing the Feature Branch to GitHub

git push -u origin feature/git-practice

### 6. Creating and Deleting the master Branch
6.1. Creating a master Branch and Pushing It
git checkout -b master
git push -u origin master

6.2. Deleting the master Branch Locally
At first, deletion failed because I was on the master branch:
git branch -D master
  error: cannot delete branch 'master' used by worktree ...
So I switched to main first and then deleted:
git checkout main
git branch -D master
git branch
### 7. Updating README on main and Pushing
git checkout main
git add .
git commit -m "Updated README in main branch"
git push -u origin main

