Basic commands used

git clone "http:/../.git"

git pull origin -> for updating the git

git remote add origin https://github.com/vinaysimhabn/docs.git
git branch -M main

git remote remove origin

git push -u origin main

git status

git checkout -f

git clean -fd

git add . ; git add -A
git commit
git commit --amend

git remote -v

git pull

git reset --hard HEAD~1
hard reset, 1 commit will be reverted 

git reset HEAD~1
soft reset, 1 commit will be reverted with changes included

Date commit update
GIT_COMMITTER_DATE="`date`" git commit --amend --date "`date`"

Author update
git commit --amend --author="Vinay Simha BN <simhavcs@gmail.com>"

git config --global user.email
git commit --amend --author="Vinay Simha BN <simhavcs@gmail.com>"

$ git config --global user.name "Vinay Simha BN"
$ git config --global user.email simhavcs@gmail.com
$ git config --global core.editor "vim"

git format-patch <git-id>

git log

git config --list
will list the .gitconfig contents

.gitconfig
---
[user]
        name = Vinay Simha BN
        email = simhavcs@gmail.com

[sendemail]
        smtpencryption = tls
        smtpserver = smtp.gmail.com
        smtpuser = simhavcs@gmail.com
        smtpserverport = 587
        confirm = auto
[http]
    sslverify = false

[color]
        ui = auto
        branch = auto
        status = auto
        diff = auto
#[diff]
 #       external = ~/git_diff_wrapper
[pager]
        diff =
[core]
        autocrlf = false
        eol = lf
        safecrlf = true
        editor = vim
[alias]
        b = branch
        bv = branch -v
        ba = branch -a
        bav = branch -a -v
        co = checkout
        d = diff --no-ext-diff
        f = fetch --prune
        l  = log --pretty=format:'%C(yellow)%h%Creset %s %C(red) %d'
        la = log --pretty=format:'%h | %s'
        ll = log --pretty=format:'%C(yellow)%h%Creset - %Cgreen%an%Cblue, %x09%ar :%x09%Creset%s %C(red) %d'
        lt = log --pretty=format:'%Cblue[%h] %Cred%d %Cgreen%ad | %C('white')%s %C('yellow')[%an]' --date=short
        #ln to show the commit number as well
        ln = log --pretty=format:'%Cblue%h %Cred* %C(yellow)%s'
        lsm = ls-files --modified
        r = remote -v
        s = status -uno
        ss = status -s
        sa = status
        show-graph = log --graph --abbrev-commit --pretty=oneline
        sno = show --name-only
        hist = log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short
        type = cat-file -t
        dump = cat-file -p
        rev = log -1 --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset'

---

git am *.patch
To apply the patches in the sequence order

patch -p1 < *.patch --dry-run ; To check the patch applies or not
patch -p1 < *.patch ; To apply the patch

git apply --reject *.patch
fix the .rej, then commit it
