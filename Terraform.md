## Introduction To Terraform

## What Is The Design Of Terraform?

![](https://github.com/uwardlaw/vater/blob/main/diagram/terraformDesign.svg)


## How to Use Terraform

## Debugging
Terraform uses state locks to prevent multiple users from modifying the same terraform resources at once.  If a task terminates prematurely or is completed unsuccessfully, terraform may not release the state lock, which causes errors.  To forcibly kill the terraform processes holding state locks run these commands
```
ps -ef | fgrep terraform | awk '{print $2}' | tee /tmp/pids
sudo kill $(cat /tmp/pids)
```
or
`sudo killall terraform`