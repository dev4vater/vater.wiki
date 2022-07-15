# `vater restart` not working
### No connection/timeout to Gitea 
Wait a few minutes (up to 10 minutes for gitea initialization) before entering the password for gitea
### Permission denied/container issues
If you are seeing a permission denied/issues with containers then perform the following inside `~/vater/control-services`:
* `sudo rm -rf data`
* `sudo docker-compose down`
* `sudo docker rmi $(sudo docker images -aq)`
Then attempt another `vater restart`