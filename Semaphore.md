## Getting Started with Semaphore
Semaphore provides a GUI that Instructors and Developers can use to interact with ansible playbooks. Some benefits of Semaphore include: 

- Build, deploy and rollback task
- Group playbooks to projects
- Manage environments, inventories & repositories
- Run playbooks from the browser
- Get notifications about playbook runs 

More Information: 
- [Website](https://ansible-semaphore.com/)

## Dashboard Display
Runs on `control` port `4000`.

Access via web browser of choice: `x.x.x.x:4000`

## Relevant Task Templates

- A Project is a place to separate management activity. Projects are useful for managing different teams, infrastructures, environments or applications. On the top left hand side, select the ``Management`` project. 

- A Template defines how to run Ansible Playbook. While tasks are running or after a task is completed, you can see the task status and running log.

From the `Management` project, task templates are:
```
Create Class
Destroy Class
```
Within a `Class` project, task templates are:
```
Create Range
Destroy Range
Revert VM
Reset VM
Rebuild VM
DCO scenario injects
Create Falling Star
Destroy Falling Star
```

## Create Class
To create a class click the run button on the right side of the screen.  A popup will appear asking you to enter the class number and the number of students in the task template.  The class number must start with a 'U' for UCWT or a 'C' for CWO.  The number of students must _**not**_ have a leading zero.

After successfully running `Create Class` template, refresh the browser.  The new class will appear as a project in the top left.

## Troubleshooting Tips
If a task fails, the first step is to rerun the task.  Occasionally with large builds instructions are not processed by `vsphere` properly and a 2nd attempt will correct this problem.

If not please create a new issue describing the task you were attempting and the error message.

## Docker
VATERs version of semaphore is a custom docker container which allows for run time variable handling.  The first time this container is built when `vater restart` is run in the day 0 directions a copy of the docker container is saved to make subsequent restarts faster.  The initial semaphore user and password are configured at that time.  To remove the docker container delete the folder `~/vater/control-services/images/semaphore` and the tar file `~/vater/control-services/images/semaphore_dynamicVars.tar`


