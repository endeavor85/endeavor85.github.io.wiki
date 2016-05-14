##### Merge from GitLab back into GitHub

For a repository originally in GitHub that is then imported into GitLab, then having several commits made in GitLab.  To merge those commits back into GitHub:

From the local checkout of the GitHub repository.

```
git pull origin
git remote add gitlab git@gitlab.com:aquilats/REPO.git
git fetch gitlab
git merge gitlab/master
git push origin
git remote remove gitlab
```

If there are additional branches, prior to removing the `gitlab` remote, run the following (for each branch).

```
git checkout origin/branch_name
git merge gitlab/branch_name
git push origin
```

Then run the following on the GitHub and GitLab repos to verify that the GitHub repo is caught up:

```
git log --pretty=oneline -n 10
```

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