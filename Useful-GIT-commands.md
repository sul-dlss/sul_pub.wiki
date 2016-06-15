# Useful GIT Commands

#### Cutting a release with a log of recent pull requests merged to master
```sh
git checkout master
git pull
git fetch -p
git log --oneline --decorate | grep 'Merge pull request' | head -n25
```