##### View un-pushed commits
```
git log origin/master..HEAD
```

##### Delete remote branch
```
git push origin :branchname
```

##### Get short revision number
```
git rev-parse --short HEAD
```
will output something like: `d74ac92`

##### Update submodule projects
When you clone a project containing submodule projects, the submodule projects are not cloned.  The following commands will clone them:
```
git submodule init
git submodule update
```