To setup the VATER demo, first follow the Day 0 control setup instructions in the README for this repo.  Then make the following modifications to the demo code for your specific network:

1. In `~/rous` run `git checkout RANSDemo` to access the demo branch of the code
2. Update the `~/rous/tasks/group_vars/all/creds.yml` to include your vsphere cluster information
3. Update the `~/rous/terraform/all.auto.tfvars` to include your vsphere cluster information
2. On the vsphere datastore, have 4 templates ready to use.  They don't need to be in any particular location but the names must be unique.  
- A router named `demo_router_template`
- A windows 10 machine named `demo_win10_student_template`
- A windows 10 machine named `demo_win10_wkst_template`
- A windows 2019 machine named `demo_win2019_template`
3. Run `vater sync -b RANSDemo` to copy the code into gitea
4. Open the semaphore GUI at `<control ip>:4000`
5. Select the `Task Template` button and run `Create Class`.  Provide the class number `U10002` and the number of students when prompted.  Class numbers must begin with a `U` for UCWT or `C` for CWO.
6. Refresh the page and select the new class from the drop down menu in the top left
7. Select the `Task Template` button and run `Create Demo`.  The demo will build in vsphere in the root folder of the datastore for the class and number of students provided. 
8. Run `Destroy Demo` to remove all VMs and networks from vsphere