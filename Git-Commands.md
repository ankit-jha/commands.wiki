## Config commands

git config --global user.name "My name is..."

git config --global user.email my_email@domain.com

git config --global -e

git config user.name "My name for this project is..." on your local project folder.

git config user.email my_email@domain.com on your local project fold

git config -e 

git config -l

## Branch commands

git branch #Shows all the local branches

git branch -r  #Shows all the remote branches

git branch -a  #Shows all the branches

git branch -m newname #Rename the branch

git branch --set-upstream-to origin dev_ankit #Creates tracking between remote dev_ankit branch and local dev_ankit branch

## Checkout commands

git checkout -b dev_new # Creates a new branch and switches to it

## Remote commands

git remote rename origin new_origin

git remote add upstream url

## Reset commands

git reset --hard origin/master # This resets your local master in sync with remote branch origin/master 

## Other Frequently Git Used Commands

git pull <remote> <branch> # Fetches and merge commits from that remote branch.

git branch --set-upstream-to=origin/<branch> <new branch> #Sets up tracking for <new branch> with remote origin/<branch> 

git clone -b develop git@github.com:ankit-jha/commands.git #Clone a specific branch

git add --patch # Displays changes to be indexed(staged) in form chunks. Makes indexing process easy.

git log --follow filename # Shows commit only for that specific file

git push -u origin dev_new  #The first time that you push dev_new branch it sets up the association between your branch and the one at origin.

git --no-ff #The --no-ff flag causes the merge to always create a new commit object, even if the merge could be performed with a fast-forward. This avoids losing information about the historical existence of a feature branch and groups together all commits that together added the feature

