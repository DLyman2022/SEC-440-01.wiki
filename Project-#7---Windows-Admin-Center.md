### Windows Admin Center
## Installing Windows Admin Center 
1) Enter powershell through ``powershell`` command in Command Prompt (cmd.exe)
2) Enter the following, once per line:
```
$url = "https://aka.ms/WACDownload"
$output = "$PSScriptRoot\WAC.msi"
Import-Module BitsTransfer
Start-BitsTransfer -Source $url -Desination $output
cd C:\
msiexec /i WAC.msi
```
* The last command will open the windows installer and begin the installation process through an Installation Wizard (standard practice). Once installed, follow through to the next step:
## Adding PC's
* Assuming you can access the WAC through ``https://fs01.(yourname).local:443...``
    - An '+ Add' --> Servers button will allow you to add MGMT (server) and wks (Windows PC)
## AD+DNS Extensions
* There will be a 'gear' in the top right corner...
* Once it redirects, scroll down to Extensions and choose the Active Directory extension (and install it... might take a moment to install). Once active, install the DNS extension using the same steps.

## Enabling Remote Management 
* First thing to do is to make sure to (as an administrator in Powershell) run ``Enable-PSRemoting -Force``, and there may be a possibility you might have to add a WindowsRM Rule. Adding it as an inbound rule should be sufficient enough. 
## Enabling RDP 
* On wks01, assuming you have no access to the box remotely, go to Control Panel ==> Systems and Security ==> System ==> Remote ==> Remote Desktop, and then "Allow remote connections to this computer"
### Current Issue for final step
* As of 12/5/21 ==> Despite resolving the flag(s) that denied access to wks01 connection initially, an odd error in which my domain admin credentials for wks01 _only_ made it difficult to complete the lab. The same credentials worked for other systems, but not wks01. 
* As of 12/6/21 ==> The fix for that is to do YOURNAME\your.name-adm, and then your password. For example, for Ricky Bobby, it would be RICKY\ricky.bobby-adm.
### WAC Implications
* I find that WAC feels much more convenient than the remote administration I have used before, Server Core tends to require a number of windows to reach one snippet of information. Consolidation is key, as being able to go between boxes either through the Powershell tab or just by clicking a box to manage... that feels so much easier. The administration is made easier this way, however that doesn't mean that things are secure-- imagine caching your domain admin password. If we assume a user has access to them, they can allow the system to use the credentials to log in to each of the boxes without much trouble. Unfortunately, convenience does not mean security is top-notch-- being secure takes more than convenience to pull off.