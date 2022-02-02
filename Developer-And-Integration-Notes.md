## Naming Conventions
All outputs from `packer` builds will be named ENCLAVENAME_DEVICENAME and will be placed in a `PACKER_TEMPLATES` folder at the root of the `VSphere` datastore.

## Specific Troubleshooting Notes and References
## Referencing group_vars
The ansible playbooks are located in `rous/tasks`.  These playbooks use variables located in YAML format in `rous/tasks/group_vars/all/*.yml` files.  Ansible by default looks for variables in `group_vars/all` [folder](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html).  To reference the variables in playbooks, you use TOPLEVEL.NEXTLEVEL.VARIABLENAME with as many nested levels required to fully define the variable. 

## Troubleshooting Gitea
`gitea` hosts a local copy of a branch of code located in the `rous` repository.  In `gitea` the branch is called `master`.  By using the `vater sync -b <branch name>` command, any specified branch of the `rous` repository is copied into `gitea`.  

If this is not successful using the CLI to clean and restart the service is the first troubleshooting step

## Removing repositories from Semaphore
When semaphore runs it will create a copy of the `gitea` repository named `repository_project#_#`.  This repository should be updated anytime the code changes in `gitea`.  If it fails to update, you can access the docker host with this command _________.  Then navigate to `/tmp/semaphore` and run the command `rm -rf repository_project#_#` Rerunning the task template will cause semaphore to make a new copy of the code in gitea