# Setup SSH
NOTE: In Bitbucket the SSH Key should be adding under the user account, not the team or repository.

In the home directory ~/ enter:
```
ssh-keygen
```
Hit enter for the default id_rsa file in the .ssh directory, and it will be stored here: /home/username/.ssh/id_rsa.pub

Add the key to the ssh-agent so you don't have to type the password each time you use the key:
```
eval `ssh-agent`

ssh-add ~/.ssh/id_rsa.pub

cat ~/.ssh/id_rsa.pub <-- to view and copy the contents of the id_rsa.pub file for Bitbucket.
```

```
git pull <-- Pull everything
git pull <branch>
```
```
git add *
git add <filename>
```
```
git commit -m "<message>"
git commit -am "<message>" <-- commits with add function and removes deleted local files from repository.
```
```
git push <-- Push everything
git push <branch> <-- Pushes a specific branch
```
# Git Credentials
### Save to Local Disk
```
git config credential.helper store
```
### Set Timeout
```
git config --global credential.helper "cache --timeout 3600" <-- 3600 = 1 hour
```
# Shared Repositories
## Pulling Changes
Visual Studio Code is used for comparing changes.
### Only remote changes
```
git pull
```
### Remote and local changes
```
git add .
git commit -m "<message>"
git pull
// Comapare changes in VS Code
git add .
git commit -m "<message>"
git push
```
# Branching Commands
## Branching A Repository
After the repository is cloned:
```
git checkout -b <new branch name> <-- Creates the branch locally and switches the local repository to the new branch.
git branch -a <-- View branches and the starred branch is the one you are using.
git commit -m "<message>"
git push --set-upstream origin <new branch name> <-- Creates the branch on the remote
OR git push -u origin <new branch name> <-- Sends files to the new branch.

```
### Move Specific Files From a Development Branch to Master
Make sure to start in the master branch.
```
git branch
* master
  <development-branch>
git checkout <development-branch> docs/
git commit -m "Merged files from the <development-branch> into the master branch"
git push
```
*Remove unnecessary files, in needed.*
## Merging Branches
First checkout the branch you want to merge into, then run the merge option on the branch you want to merge from.
```
git checkout <master-branch>
git merge <development-branch>
```
### Merging Specific Directory
First checkout the branch you want to merge into, then run the checkout option on the branch you want to merge from and add the location of the directory in relation to project root.
```
git checkout <merge-to-branch>
git checkout <merge-from-branch> <file>/<location>
```
### Merging Specific File
First checkout the branch you want to merge into, then run the checkout option on the branch you want to merge from and add the location of the file in relation to project root.
```
git checkout <merge-to-branch>
git checkout <merge-from-branch> <file>/<location>/<filename>.ext
```
## Rename a Branch
```
git checkout <old-name>
git branch -m <new-name>
git push origin -u <new-name>
git push origin --delete <old-name>
```
# BitBucket Settings
Remove the window prompt.
```
git config --global --replace-all credential.interactive false
git config --global --replace-all credential.modalPrompt false
```
# Resetting Changes Locally
## Reset an Add
Removes a file from staging after an "add".
```
git reset filename.txt
```
Removes all files from staging after an "add".
```
git reset
```
## Reset a Commit
Undos the last commit and preserves the changes to your files.
```
git reset --soft HEAD~1
```
Reverts back to your last commit.
```
git reset --hard HEAD~1
```
*NOTE: You may want to do a "pull" after a hard reset.*

# Tagging Commands
## Tagging A Repository
```
git tag -a <tag name> -m "<tag description>"
```
## Push Tags to Remote Repository
```
git push origin --tags
```
## Deleting Tags
### Delete Remote Tag
```
git push --delete origin <tag name>
```
### Delete Local Tag
```
git tag -d <tag name>
```
## Bundle
### Bundling a Branch
```
git bundle create <bundle-name>.bundle <branch/name>
```
### Clone a Bundle
```
git clone <bundle-name>.bundle

git checkout <branch/name>
```
### Move Bundle the Master Branch
```
git branch -m master
```
### Disconnect the Master Branch from the Origin
```
git remote remove origin
```
#### Push Bundle to Repository
```
git add .
git commit -m "<message>"
git remote add origin <remote repository URL>
git push origin master
```
# Logs
## Exporting to a File
Exports a tab separated CSV file. (%x09 = \t)
https://git-scm.com/docs/git-log#_pretty_formats 
[--pretty=format](https://git-scm.com/docs/git-log#_pretty_formats)
```
git log --since="2021-05-01" --pretty=format:"%h%x09%an%x09%ar%x09%s" > ~/Desktop/log.csv
```