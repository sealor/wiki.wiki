# Create a new github repository from command line
	curl -i -u sealor -X POST -d '{"name":"the_repo_name"}' https://api.github.com/user/repos
	git remote add origin https://github.com/sealor/the_repo_name
	git push -u origin master
