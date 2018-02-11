### Repo Rulz

:pushpin: always comment the code that you added

:pushpin: don't uncomment code without adding a small explanation why that code is uncommented

:pushpin: when adding code, use the linter to make sure that your syntax is correct

:pushpin: use a tag when a feature is finished and you want to merge the branch

```sh
// sync to the last changes on feature branch
git checkout <feature-branch>
git pull
// sync to the last changes on master branch
git checkout <release-branch>
git pull
// merge feature branch into master branch
git merge --no-ff <feature-branch>
// push changes to github
git push
// add a tag to mark the change
git tag -a branch-<feature-branch> -m "Merge <feature-branch> into <release-branch>"
git push origin branch-<feature-branch>
// delete the branch locally
git branch -d <feature-branch>    
// delete the branch on github
git push origin :<feature-branch>
```
