
### Note: you must have access to the build repo in order to install VATER fully and build training labs
If you do not have access to this private repo during development you can either forgo it by removing the git configuration for the setup_repo in `~/vater/control-services/bin/configure_git.sh` or ask permission from the project manager.

***

## Steps to install VATER
1. Create a Virtual Machine that has network access to the hosted platform (VSphere, Microsoft Azure, AWS) and access to the internet
### Virtual Machine Minimum Requirements
> * Hostname: control
> * OS: Ubuntu 20.04
> * CPU: 2vCPU
> * Memory: 4GB RAM
> * Storage: 60GB Storage minimum in `/`

2. While installing Ubuntu, create a user called `control` with their home directory: `/home/control/`

3. In `/home/control/` git clone https://github.com/dev4vater/vater

4. Once the VATER repo is cloned, run `./vater/control-services/bin/setup.sh` -- this will install required software and will require user interaction to configure VATER
> ![image](https://user-images.githubusercontent.com/36013253/200363373-8805cadd-2e36-424c-a1e3-1bec5e7ca337.png)
> ![image](https://user-images.githubusercontent.com/36013253/200365234-6b0c9580-2616-4887-aa0c-c01d24b2cf3e.png)

There will be a point where it asks to save ssh keys to github.com settings. This is the location where to save those ssh keys:
> ![image](https://user-images.githubusercontent.com/36013253/200366666-b7bf16ff-ee00-453a-813c-78e0dfe97ed2.png)

These environment variable defaults should be changed for production:

>![image](https://user-images.githubusercontent.com/36013253/200367514-e1fe65bd-3838-4777-85eb-71f94367f2be.png)

Please setup a static ip address for the control VM:

>![image](https://user-images.githubusercontent.com/36013253/200367793-8eeaea06-1490-4073-afae-c8084bfad823.png)


5. After VATER has been installed and configured, run `vater restart`
> The first time VATER restarts, it will check if the semaphore image is built. If it is not built it will take ~ 20min

> Please wait ~ 1min before entering passwords for gitea or semaphore. If a timeout occurs, give more time for the service to restart before entering the password

> ![image](https://user-images.githubusercontent.com/36013253/200370553-a69fddae-e965-4409-9ed8-9997d37b17e0.png)

***

At this point VATER should be installed. If there are any issues with VATER restart, please check the troubleshooting page.


