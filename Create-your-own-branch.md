It might be good practice for each of us to have a branch that we can push to. This allows for two things:
1. Backing up progress without affecting the dev branch
2. Sharing your progress with others, again, without affecting the dev branch

To do so, just run:

git checkout -b <New-Branch-Name>

add, commit, and push like you would normally, and then when you want to merge into the dev branch, do:

git checkout dev
git merge <Your-branch-Name>