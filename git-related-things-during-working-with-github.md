1. to get started with the git

`sudo apt-get install git
`

2. create the new folder on your local machine 

`mkdir pinerepo`

`git init`

3. create the ssh key 

`git config --global user.name `

`cd /usr/bin`

`ssh-keygen`

`cat ~/.ssh/id_rsa.pub`

`ssh-add -l`

`ssh-add ~/.ssh/id_rsa`

4. when you have changes locally and want to push to the remote git branch 

` git status`

` git add .`

`git commit -m 'monitoring the parameters during training of the model'`

` git remote -v`

` git fetch`

`git pull`

`git push -u origin master`


> I met an error when running " git push origin master"
fatal: 'Jennychen66/pinerepo.git' does not appear to be a git repository
fatal: Could not read from remote repository.
Please make sure you have the correct access rights
and the repository exists.


` git remote remove origin`
 `git remote -v`

 `git remote show`
 `git remote rm origin`
 `git remote add origin Jennychen66/pinerepo.git ` 

4. git help wiki 

https://help.github.com/articles/fetching-a-remote/ 

5. How to update the password of git repo
![image](https://user-images.githubusercontent.com/39254430/47332544-2f3f4b00-d6b2-11e8-8747-9dd746f1d397.png)

+++++++++++++++++++++++++++++++++++++++++++++

git command

+++++++++++++++++++


`git commit -m "newly create "`
`git status`
`git cherry-pick 6b1abb352590d5e1885bc15ad8bdf57d34116507`
`git checkout isilon-dev`
`git show 6b1abb352590d5e1885bc15ad8bdf57d34116507`
`git log`
`git checkout master`
`git checkout -b isilon-dev origin/master`
`git remote add isilon-dev`
`git push -u origin master -f`


* [how to delete remote branch](https://www.git-tower.com/learn/git/faq/delete-remote-branch) : `git push origin --delete revert-2-jenny-gui2`