## Failed to install inventory: cannot decrypt access key, perhaps encryption key was changed
This issue is related to the access_key (semaphore) not being the same between what is stored in the semaphore_db and the control-vm calling out to ansible. This could be caused by conflicting keys (other keys called semaphore) or the semaphore_db incorrectly initializing. The following steps should resolve that issue:
* Navigate to your hosted Ansible Semaphore (<host-ip>:4000) **Key Store**
* Delete the control ssh key
* Click "new key" and call it "control", the type is SSH-key
* Copy the semaphore ssh key from your control-vm where it says private key\*, if you don't have a semaphore key, create one with ssh-keygen
* In inventory, click localhost and ensure it's using the 'user credentials' of 'control'





**\*Note** only copy between the header -----BEGIN OPENSSH PRIVATE KEY------ and footer ----END OPENSSH PRIVATE KEY------

## Semaphore web GUI not available
Run `vater restart -s semaphore`

Refresh the webpage. 