# Create a new github repo with curl
	curl -i -u sealor -X POST -d '{"name":"the_repo_name"}' https://api.github.com/user/repos
	git remote add origin https://github.com/sealor/the_repo_name
	git push -u origin master

# Push to GitHub pull-request

Example:

[user](https://github.com/user) wants to merge X commits into [sealor:main](https://github.com/sealor/my-repo/tree/main) from [user:main](https://github.com/user/my-repo/tree/main)

```
# assume new commits in branch "user-main"
git remote add other git@github.com:user/my-repo.git
git push user user-main:main
```