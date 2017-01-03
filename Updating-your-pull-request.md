To keep your pull request up to date with last master do the following.

```
git checkout master
git pull origin master
git checkout <branch>
git rebase --no-ff origin/master
```