### Milestone 6 Virtual Machine Customization
* Create a new Windows Server template (with VMware tools) using the windows server ISO.
* login to the VM and go to the file manager and select the VM disc and run "setup64"
* Go thought the creation process and when done, export the VM as a template

**Creating the Customization specification**
* In vcenter, go to Vm customizations and specifications
* Specification and alter the following settings
###### Security ID 
###### Host Name (Use Name from VM Deployment) 
###### Admin Password 
###### Time Zone 
###### IP Address (Ask During VM Deployment) 
###### DNS Server 
###### Gateway (Ask During VM Deployment) 
###### Owner 
###### Domain Join 

* Once complete create a new VM from the template and apply the VM customization specs that was created.
* The customization specs will be applied after the the VM has been created and has been turned on.



 