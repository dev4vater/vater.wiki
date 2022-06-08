To setup the VATER demo, first follow the Day 0 control setup instructions in the README for this repo.  Then make the following modifications to the demo code for your specific network:

1. In `~/rous` run `git checkout demo` to access the demo branch of the code
2. Modify the `~/rous/terraform/variables.auto.tfvars` file to include your vsphere cluster information
3. Modify the `~/rous/tasks/group_vars/all/creds.yml` to include your vsphere cluster information. 
4. On the vsphere datastore, have 4 templates ready to use.  They don't need to be in any particular location but the names must be unique.  
- A router named `demo_Rtr_template`
- A windows 10 machine named `demo_win10_wkst1_template`
- A windows 10 machine named `demo_win10_wkst2_template`
- A windows 2019 machine named `demo_win2019_template`
5. Run `vater sync -b demo` to copy the code into gitea
6. Open the semaphore GUI at `<control ip>:4000`
7. Select the `Task Template` button and run `Create Class`.  Provide the class number `U10002` and the number of students when prompted.  Class numbers must begin with a `U` for UCWT or `C` for CWO.
8. Refresh the page and select the new class from the drop down menu in the top left
9. Select the `Task Template` button and run `Create Demo`.  The demo will build in vsphere in the root folder of the datastore for the class and number of students provided. 