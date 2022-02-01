## Referencing group_vars
The ansible playbooks are located in `rous/tasks`.  These playbooks use variables located in YAML format in `rous/tasks/group_vars/all/*.yml` files.  Ansible by default looks for variables in `group_vars/all` [folder](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html).  To reference the variables in playbooks, you use TOPLEVEL.NEXTLEVEL.VARIABLENAME with as many nested levels required to fully define the variable. 

## Troubleshooting Gitea
`gitea` hosts a local copy of a branch of code located in the `rous` repository.  In `gitea` the branch is called `master`.  By using the `vater sync -b <branch name>` command, any specified branch of the `rous` repository is copied into `gitea`.  

If this is not successful using the CLI to clean and restart the service is the first troubleshooting step

## Removing repositories from Semaphore
When semaphore runs it will create a copy of the `gitea` repository named `repository_project#_#`.  This repository should be updated anytime the code changes in `gitea`.  If it fails to update, you can access the docker host with this command _________.  Then navigate to `/tmp/semaphore` and run the command `rm -rf repository_project#_#` Rerunning the task template will cause semaphore to make a new copy of the code in gitea

## Packer Intro
Packer Docs
- [Terminology](https://www.packer.io/docs/terminology)
- [Commands](https://www.packer.io/docs/commands)
- [HCL Templates](https://www.packer.io/docs/templates/hcl_templates)

## Packer Examples
[Pack_Everything](https://github.com/rylagek/pack_everything) - repo with Generic Packer Builds - **active development**

[Windows Walkthrough](https://www.danielmartins.online/post/hashicorp-packer-build-hcl-windows-10-pro-using-vmware-vsphere-iso-builder)

*Nix
- preseed (ubuntu <= 18.04)
- cloud-init (ubuntu 20.04+)
[Blog](https://beryju.org/blog/automating-ubuntu-server-20-04-with-packer) and [Code](https://github.com/BeryJu/infrastructure/tree/master/packer)
- kickstarter (rocky/centos)
[Rocky8 example](https://github.com/eaksel/packer-Rocky8)

Chaining 
- https://medium.com/swlh/chaining-machine-image-builds-with-packer-b6fd99e35049
- https://github.com/uwardlaw/vater/issues/130