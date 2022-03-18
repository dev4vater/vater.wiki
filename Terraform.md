## Introduction To Terraform
--------------------------------
Terraform is an infrastructure as code tool that allows the user to define virtual resources in human-readable configuration files that can be used to track infrastructure, automate changes, and standardized configurations. By implementing this resource in VATER, it will allow a consistent workflow and aid in the management of all the infrastructure.

Terraform creates and manages resources through their application programming interfaces. There are three core stages in the Terraform workflow:
- **Write**: The developer can define resources. In reference to VATER, the developer can create a configuration to deploy an application on virtual machines in the network. 
- **Plan**: Terraform creates an execution plan describing the infrastructure it will create, update, or destroy based on the current infrastructure configuration.
- **Apply**: Terraform provisions your infrastructure and updates the state file.

More Information: 

- `Terraform <https://www.terraform.io/intro>`


## How is Terraform designed within VATER?

![](https://github.com/uwardlaw/vater/blob/main/diagram/terraformDesign.svg)


## Getting Started with Terraform
----------------------------------
Terraform is an infrastructure as code tool that allows the user to define virtual resources in human-readable configuration files that can be used to track infrastructure, automate changes, and standardized configurations. By implementing this resource in VATER, it will allow a consistent workflow and aid in the management of all the infrastructure.

Terraform creates and manages resources through their application programming interfaces. There are three core stages in the Terraform workflow:

- **Write**: The developer can define resources. In reference to VATER, the developer can create a configuration to deploy an application on virtual machines in the network. 
- **Plan**: Terraform creates an execution plan describing the infrastructure it will create, update, or destroy based on the current infrastructure configuration.
- **Apply**: Terraform provisions your infrastructure and updates the state file.

More Information: 

- `Terraform <https://www.terraform.io/intro>`__

Configs
-------

- **Jinja2**: Jinja2 is a template engine for the Python programming language. Template systems allow designers and developers to work with templates that automatically generate custom pages. They reuse static page elements while defining dynamic elements based on parameters. 

- **Ansible**: Ansible uses Jinja2 for a configuration file, then deploys that configuration file to muliple environments and supply the correct data (IP addresses, hostname, version) for each environment.

- **Terraform**: Terraform states is the mechanism via which it keeps track of resources that are actually deployed in the range. Project workspaces allow you to have multiple states in the same backend, tied to the same configuration. This allows you to deploy multiple distinct instances of the same infrastructure.

Execution
---------

- Semaphore is a web interface for running Ansible playbooks. The playbooks define a set of hosts to configure and a list of tasks to be performed. 
- When a task is selected for execution ("Create Range"), Terraform configuration files are created using the Jinja2 template.
- A Terraform project workspace is created that will allow the deployment of multiple distinct instances of the VMs. 
- The Terraform apply while make the changes to the infrastructure resources to match the desired state (as specified by the Terraform config file).
- Once Terraform apply is run, Terraform must store the state about the managed infrastructure. This will allow Terraform to keep track of metadata, map real world resources to the configuration file, and improve performance for large infrastructure.



## How to Use Terraform

### Debugging
#### Lock State Errors
Terraform uses state locks to prevent multiple users from modifying the same terraform resources at once.  If a task terminates prematurely or is completed unsuccessfully, terraform may not release the state lock, which causes errors.  To forcibly kill the terraform processes holding state locks run these commands
```
ps -ef | fgrep terraform | awk '{print $2}' | tee /tmp/pids
sudo kill $(cat /tmp/pids)
```
or
`sudo killall terraform`

#### Hanging Tasks
If semaphore is hanging and not showing helpful errors or warnings, [plan](https://www.terraform.io/cli/commands/plan) and [apply](https://www.terraform.io/cli/commands/apply) are two helpful Terraform CLI commands.
`terraform plan -out fileName` and `terraform apply "fileName"` allow for troubleshooting terraform specifically and in a more isolated manner. The `plan` command will ask for inputs to define variables - these can be found in `groupvars/all/folderOfThingToDebug` along with the global var files

Note: vm path should be `class/student` aka the prev 2 answers combined give you the final answer
