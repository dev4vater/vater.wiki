These notes are specific to Labnet transitions but will largely apply for any network VATER is moved to

# Network
Labnet is an air gapped network used for training purposes.  Control and all required VM templates are moved onto Labnet prior to production.  Control has several internet dependencies which much be initialized prior to the move or removed once its on Labnet.  Vsphere VLANS 2000-2999 have been dedicated for this projects use.

# Setup
Day 0 setup instructions must be complete while Control is connected to the internet.  Setup installs all the required tools, dependencies and performs a git pull for the vater and rous repos.  The `vater restart` CLI command will build the docker containers for gitea and semaphore for the first time, which also has internet dependencies.  Once these containers are built they do not require internet connections.

# Control
Take a initial snapshot of the control VM once transferred.  On the airgaped network recovery from errors is more difficult.

The control VM on Labnet is named `cotr-rng-ctrl01`, has a hostname of `cotr-rng-ctrl01.labnet.af.mil`, and has a static network configuration of:
```
addresses: [10.10.103.252/22]
gateway4: 10.10.103.254
nameservers:
  addresses: [33.30.0.4, 33.3.0.17, 33.30.0.200]
```
Update ssl keys and certs for Control, located in `~/rous/vms/control`. Also in that location, `locations.txt` has the commands to create the folder and place the required files there.
```
key: /etc/cotr-ssl/live/cotr-rng-ctrl01.labnet.af.mil/cotr-rng-ctrl01key.pem
cert: /etc/cotr-ssl/live/cotr-rng-ctrl01.labnet.af.mil/cotr-rng-ctrl01.pem
```

`locations.txt` also specifies the directory to move the nginx configuration file to so that the links on labnet's splash page point to control's semaphore gui. Run these commands to initialize the nginx server and allow the seamaphore gui to be accessible.

```
systemctl stop nginx
systemctl start nginx
vater restart -s semaphore
```
 
The updated control will replace the old version on Labnet.  The links on the Labnet splash page point to the VMs DNS name to allow for easy access to the semaphore GUI.  To access gitea replace the port in the address bar with `3000` after accessing semaphore.  

# IADS Control
## High Tide 
The management IP will need to be changed to the Labnet subnet. To do so, update the IP on interface ens192 to the desired IP in the ``/etc/netplan/00-installer-config.yaml``. Run ``sudo netplan apply``, followed by the ``update-conf.sh`` script located in ``/home/control/``. This script will update all existing configuration files with the currently set management IP and restart the effected services.

The exercise IP on interface ens224 shouldn't need to be changed, but if it does the update will have to be performed manually. Instructions on how to do this are provided in the ``update-conf.sh`` script.

# Terraform
The command `terraform init -upgrade` is required to install new terraform modules, provider compatibility among other things.  This command must be run on control prior to Labnet transfer and must be removed from all ansible scripts once on Labnet because it has internet dependencies. 

Terraform variables are held in `rous/terraform/all.auto.tfvars`.  The top section which includes vsphere variables must be modified to fit Labnets vsphere cluster.  Change the values for vsphere credentials in `rous\terraform\variables.auto.tfvars`.  A new variable must be added `vsphere_distributed_switch` to reference the cluster's distributed switch. This variable needs to be defined in `all.auto.tfvars`, declared in `variables.tf`, passed to the module in `main.tf` and defined in the modules `variables.tf` file.  Repeat the same actions for `vlan` to allocate a vlan for each student.  When defining the vlan variable in `all.auto.tfvars` the default value is `2000`.  Don't include an entry for `vlan` in `variables.tf`.

Vsphere variables for Labnet are:
```
vsphere_server = "10.10.103.4"
vsphere_datacenter = "lbnt-edge-dc01"
vsphere_datastore = "cotr-mdt-ds02"
vsphere_host = "lbnt-ops-vmh56.labnet.af.mil"
vsphere_resource_pool = "cotr-dco"
vsphere_distributed_switch = "cotr-edge-vdsw01"
rootFolder = "17S"
managementNet = "KSLRCOTRMGMT"
```

The vsphere networks section must be modified in all `.tf` files containing network resource blocks (ex. sisi.tf, dco.tf).  When testing on ducknet, terraform builds a standard virtual switch, creates a standard port group, waits for the port group to build and then references the new network.  On Labnet there needs to be 1 data block to reference the distributed switch for the file.  

```
data "vsphere_distributed_virtual_switch" "vds" {
  name = var.vsphere_distributed_switch
  datacenter_id = data.vsphere_datacenter.dc.id
}

```

After this block have terraform build the distributed port groups for all required networks.  Then terraform waits 60 seconds for the port groups to build before pulling the network information from vsphere for use later when cloning the VMs. 

```
resource "vsphere_distributed_port_group" "test"{
  name = "${var.class}_${var.team}_${var.testName}"
  distributed_virtual_switch_uuid = "${data.vsphere_distributed_virtual_switch.vds.id}"
  active_uplinks = ["${data.vsphere_distributed_virtual_switch.vds.uplinks[0]}",
                    "${data.vsphere_distributed_virtual_switch.vds.uplinks[1]}"
                  ]
  number_of_ports = 8
  vlan_id = "${var.vlan}"
}

#wait time to ensure port group is built before reference
resource "time_sleep" "wait_on_networks" {
  depends_on = [vsphere_distributed_port_group.test]
  create_duration = "60s"
}
data "vsphere_network" "test" {
  name = "${var.class}_${var.team}_test"
  datacenter_id = data.vsphere_datacenter.dc.id
  depends_on = [time_sleep.wait_on_networks]
}
```

# Ansible
First you must modify vsphere credentials in `~/rous/tasks/groupvars/all/creds.yml`.  Also add a file `~/rous/tasks/groupvars/all/vlans.yml` and include the following entries
```
fallingStar:
  team01: 2001
  team02: 2002

```
Remove all `terraform init` tasks in the ansible playbooks and then test all scripts for any additional internet dependencies.  In the playbook `createFallingStar.applyEnclave.yml` add to the `apply for {{ item }}` task another variable `-var=vlan={{ fallingStar[item] }}`.  This will pass the vlan values to terraform.

# Semaphore 
Need to update IP address for control in the semaphore GUI.  Update in the following locations
- management/environment
- management/inventory - control and localhost
- management/playbook repo
- <project>/playbook repo
- <project>/inventory - control

# Creating Website Certs
Exercises with instructor management GUIs outside of Semaphore will need their own SSL/TLS certs generated and installed on the specified VM.  Certs will be held in `I:/Development/VATER/Certs` and be labeled by project.  Transfer certs to the required VMs and ensure the links in the splash page are working properly. 