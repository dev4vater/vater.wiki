## Referencing group_vars
The ansible playbooks are located in `rous/tasks`.  These playbooks use variables located in YAML format in `rous/tasks/group_vars/all/*.yml` files.  Ansible by default looks for variables in `group_vars/all` [folder](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html).  To reference the variables in playbooks, you use TOPLEVEL.NEXTLEVEL.VARIABLENAME with as many nested levels required to fully define the variable. 


