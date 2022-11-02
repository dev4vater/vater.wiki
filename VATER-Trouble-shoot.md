# `vater restart` not working
### No connection/timeout to Gitea 
Wait a few minutes (up to 10 minutes for gitea initialization) before entering the password for gitea
### Permission denied/container issues
If you are seeing a permission denied/issues with containers then perform the following inside `~/vater/control-services`:
**Warning **this will delete and remove images for a clean start.
* `sudo rm -rf data`
* `sudo docker stop $(sudo docker ps -aq)`
* `sudo docker rmi $(sudo docker images -aq)`
* `vater clean`
Then attempt another `vater restart`