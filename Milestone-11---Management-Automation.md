### Management Automation
**Install powerCLI on MGMT**
* on MGMT, in a terminal, to install powershell and other resources
###### sudo snap install powershell --classic
* to install Microsoft visual code
###### sudo snap install code --classic
###### code --install-extension ms-vscode.Powershell
* now once everying is installed use the command to get into powershell from the terminal
###### pwsh

**in powershell**
* install vsphere powerCLI (say yes to all [A])
###### Install-Module VMWare.PowerCLI -Scope CurrentUser
* can confirm of installation
###### Get-Module VMWare.PowerCLI -ListAvaliable

**testing the connection to vcenter**
###### Set-PowerCLIConfiguration -InvalidCertificateAction ignore
###### Set-PowerCLIConfiguration -ParticipateInCeip $false -Scope User
* now connect to vcenter (the user is administrator@vsphere.local) with its password.
###### Connect-VIServer -Server Vcenter-ari.ari.local
* if connected properly, you can check all avaliable VMs
###### Get-VM

**creating code**
* code to export VM settings to a CSV file.
![image](https://user-images.githubusercontent.com/47860515/113639346-f0fe3200-9646-11eb-8ae6-e8608ac71f3d.png)
