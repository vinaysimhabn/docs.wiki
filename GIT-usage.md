Basic commands used

git remote add origin https://github.com/vinaysimhabn/docs.git
git branch -M main

git push -u origin main

git checkout -f

git clean -fd

git add .
git commit
git status

Date commit update
GIT_COMMITTER_DATE="`date`" git commit --amend --date "`date`"

Author update
git commit --amend --author="Vinay Simha BN <simhavcs@gmail.com>"