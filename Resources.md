# Ansible
- [Deploy VM from template](https://docs.ansible.com/ansible/latest/scenario_guides/vmware_scenarios/scenario_clone_template.html)
- [Playbooks](https://docs.ansible.com/ansible/latest/user_guide/playbooks_intro.html)
- [AWK Playbooks for vCenter](https://www.robvit.com/ansible-tower-awx/ansible-vmware-playbook-examples/)
- [Playbook Keywords](https://docs.ansible.com/ansible/latest/reference_appendices/playbooks_keywords.html)
- [Dynammic vCenter inventory](http://vcloud-lab.com/entries/devops/ansible-for-vmwary-using-vmware-vm-inventory-dynamic-inventory-plugin)
- [Implicit localhost](https://docs.ansible.com/ansible/2.6/inventory/implicit_localhost.html)
- [vCenter guide](https://pelegit.co.il/how-to-run-ansible-on-vcenter/)
- [Primary Ansible reference for VMware](https://docs.ansible.com/ansible/latest/collections/community/vmware/index.html#scenario-guide)

# Containers
[Root user in Semaphore](https://stackoverflow.com/questions/61683448/how-to-run-bash-as-user-root-on-alpine-images-with-docker-su-must-be-suid-to-w)

# Gitea

# Semaphore
- [Semaphore dockerfile](https://github.com/ansible-semaphore/semaphore/blob/develop/deployment/docker/dev/Dockerfile)
- [API](https://ansible-semaphore.com/api/)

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