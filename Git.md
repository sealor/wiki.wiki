# Push to GitHub pull-request

Example:

[user](https://github.com/user) wants to merge X commits into [sealor:master](https://github.com/sealor/my-repo/tree/master) from [user:master](https://github.com/user/my-repo/tree/master)

```
# assume new commits in branch "user-main"
git remote add other git@github.com:user/my-repo.git
git push user user-main:main
```