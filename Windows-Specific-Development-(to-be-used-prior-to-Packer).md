Making the most of your answer file

Set static IP - component Microsoft-Windows-TCPIP
Add `interface`
Set `Ipv4(6)Settings`
`UnicastIpAddress` is the static ip - set as desired

Set DNS - component Miscrosoft-Windows-DNS-Client

Scripting Server setup and management
Use AD DS configuration wizard to generate the powershell scripts needed
first: Domain controller (root)

Child DC
set root DC as DNS server `Set-DnsClientServerAddress -Interface $InterfaceNumber -ServerAddress ('xxx.xx.xx.x', ...)` where interface number is the interface you want (found via `Get-NetIPInterface`)

Scripting:
Install [windows feature](https://social.technet.microsoft.com/wiki/contents/articles/29380.install-adds-using-powershell.aspx)
Then run the above scripts
add `-SafeModeAdministratorPassword (convertto-Securestring -AsPlainText -Force asd@123)`
add `-SkipPreChecks`

View Logging:
https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/troubleshooting-domain-controller-deployment

Windows File transfers (faster than packer file provisioner)

Using ORCA to create silent installs of MSI

For simplicity - add second interface for DHCP internet access w/ dev environment and remove w/ packer ps provisioner

https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-psdrive?view=powershell-7.2
`$cred = Get-Credential -Credential Contoso\ServiceAccount New-PSDrive -Name "S" -Root "\\Server01\Scripts" -Persist -PSProvider "FileSystem" -Credential $cred -Scope Global`


