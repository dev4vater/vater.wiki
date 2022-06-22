General vyos build method:
1. We build the `vyos.iso` we use from source using https://github.com/vyos/vyos-build

2. Once you have the ISO, we put it in the build folder along with the `main.pkr.hcl`, `variables.pkr.hcl` file and the `variables.autopkrvars.hcl` file.
(`.autopkrvars.hcl` can also be written as `pkrvars.hcl`)
3. We can then use our regular packer commands (init, fmt, validate, build) and flags.

<br>

Vyos `main.pkr.hcl` explained:
The source block needs to include as many `network_adapters` as we require interfaces - including one development interface specifically for the packer build process. So if our template needs 3 interfaces we need to have 4 `network_adapters` in our initial build.

Also in the source block, we have a specific `boot_command`:
```
 boot_command = ["<enter>",                                                                                         
"<wait60>",                                                                                                      
"vyos<enter><wait2>",                                                                                            
"vyos<wait><enter><wait2>",                                                                                      
"install image<enter><wait2>",                                                                                   
"<enter><wait2>",                                                                                                
"<enter><wait2>",                                                                                                
"<enter><wait2>",                                                                                                
"Yes<enter><wait2>",                                                                                             
"<enter><wait5>",                                                                                                
"<enter><wait2>",                                                                                                
"<enter><wait2>",                                                                                                
"vyos<enter><wait2>",                                                                                            
"vyos<enter><wait2>",                                                                                            
"<enter><wait10>",                                                                                               
"reboot<enter><wait1>",                                                                                          
"Yes<enter><wait2m>",                                                                                            
"vyos<enter><wait2>",                                                                                            
"vyos<enter><wait2>",                                       # Up to this point these are all standard and should not change much                                                                                      
"configure<enter><wait5>",                                  # Configuration is where we become build specific                                                                                   
"set interface ethernet eth4 address dhcp<enter><wait5>",   # We set the last interface number as our development network dhcp interface                                                      
"set service ssh<enter><wait5>",                                                                                 
"commit<enter><wait5>",                                                                                          
"save<enter><wait5>",                                                                                            
"delete interface ethernet eth4 hw-id<enter><wait5>",       # Once again - specifically the last interface (here we are just removing the hardware ID)                                                        
"commit<enter><wait2>",                                                                                          
"save<enter><wait2>",                                                                                          
"exit<enter><wait2>"]                                       
```

That concludes the special details in the `source` block.

Provisioning Vyos:
In the provisioning blocks there are two things we can and should do.
1. Set interface `IP` and delete `hw-id` for each network adapter
- We need to delete the hw-id to prevent any id conflicts in the scenario where we are using multiple routers from our template in the same network. When we delete it the hw-id will be randomly generated when needed
2. Set any mirroring or span ports we might need

First we'll look at 1 with our example of needing a template with 3 interfaces:
```
  provisioner "shell" {
    inline = [
      "source /opt/vyatta/etc/functions/script-template",                  # with these two lines
      "configure",                                                         # we enter configuration mode
      #        "load /tmp/config.boot",
      #        "commit"
      "set interface ethernet eth0 address xxx.xx.xx.x/xx",                # here we start configuring inline instead of a file
      "commit",                                                            # for each interface we need to set the address with mask and commit and save
      "save",
      "delete interface ethernet eth0 hw-id",                              # then delete the hw-id and commit and save
      "commit",
      "save",
      "set interface ethernet eth1 address xxx.xx.xx.x/xx",
      "commit",
      "save",
      "delete interface ethernet eth1 hw-id",
      "commit",
      "save",
      "set interface ethernet eth2 address xxx.xx.xx.x/xx",
      "commit",
      "save",
      "delete interface ethernet eth2 hw-id",
      "commit",
      "save",
      "set interface ethernet eth3 address xxx.xx.xx.x/xx",
      "commit",
      "save",
      "delete interface ethernet eth3 hw-id",
      "commit",
      "save",

    ]
    inline_shebang = "/bin/vbash"                                          # finally we are sure to tell the shell to execute with vyos' `vbash`
    timeout        = "0h0m30s"                                             # and set a timeout based on the number of configurations we're completing
  }
```

Now we'll look at 2 in the same context with the added caveat that we want to make eth3 a span port that receives all of the traffic going through our router 
```
 provisioner "shell" {
    inline = [
      "source /opt/vyatta/etc/functions/script-template",
      "configure",
      #        "load /tmp/config.boot",
      #        "commit"
      "set interfaces ethernet eth0 mirror egress eth3",
      "set interfaces ethernet eth1 mirror egress eth3",
      "set interfaces ethernet eth2 mirror egress eth3",
      "set interfaces ethernet eth0 mirror ingress eth3",
      "set interfaces ethernet eth1 mirror ingress eth3",
      "set interfaces ethernet eth2 mirror ingress eth3",
      "commit",
      "save",

    ]
    inline_shebang = "/bin/vbash"
    timeout        = "0h0m30s"
  }
```
Notice we are completely ignoring our development interface - we will only use that for our internet dependencies and then when we use terraform we simple will ignore that network adapter and not "plug it in". The system will seem completely normal because it is the highest number missing - not for example eth0 missing.