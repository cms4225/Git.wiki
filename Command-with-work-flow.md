###  Update the repository
```
git clone ${your home link}
cd ${the directory}
git remote add upstream ${public workplace link}
git fetch upstream
git rebase upstream/master
git push
```

### Commit the code
1. Fork the repository to your home on Web.
2. Keep the master, and create the new branch on Web.
3. Clone the branch. Checkout code from your repository.
`git clone -b ${Branch Name} ${your home link}`
4. Do your code change.
5. 
**Will Keep Update!**
 
### Other command
```
git --version
> git branch * master
> git branch * {$BranchName}

Please add git config via following commands to setup your git env.
# Assign mirror server
git config --global url."https://".insteadOf git://
# Make git push only to push current branch
git config --global push.default current
# Disable ssl verify
git config --global http.sslverify false
# Set user name
git config --global user.name “your name”
# Set e-mail
git config --global user.email "your e-mail"
# Enable colors for git output
git config --global color.ui true
# Setting default editor is vim
git config --global core.editor "vim"
# Save your account/password for git push
git config --global credential.helper store
# Create git command alias (you can create more for yourself)
git config --global alias.st status

```