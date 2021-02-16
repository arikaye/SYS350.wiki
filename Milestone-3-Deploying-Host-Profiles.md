### Deploying Host Profiles
* I enabled SSH on the ESXI server by going to the EXSI host and pressed the enable button.
* when I ran "esxtop" while I was sshed into the EXSI server and I was flooded with numbers with nothing to indicate what they were for, though a lot of the were "0.00".

**Host Profiles**
Host profiles are used to quickly configure settings on multiple hosts quickly. This allows for the rapid configuration of hosts and removes then need to make these same modifications by hand.   

**Adding host profiles**
* first step is to extract a base host from a nested box and modify that host to your specifications.
* once extracted go to "policies and profiles" and select your host profile and start editing. 

* to add the host profile, select the cluster or host and import the Host profile.
* to apply the host profile, you need to check to see if the host is compliant. if not got to edit host customization and add a password then press remediate. Assuming all goes well the host(s) will be compliant (will show it with a checkmark) with the host profile once done.

**settings changed**
* Added a new virtual switch called vSwitch1. (There will be a new virtual switch available for use in addition to the virtual switch vSwitch0)
* Added a new user called bacon. (A new user called bacon will be able to log into the nested servers with the role of administrator)
* Created a MOTD "the food of the day". (The message of the day will always be the food of the day)
* Added a new port group "pancake". (there is a new port group that points to the same location and the VM network default setting)
* Created a new system role "dummy". (a new system role has been added called dummy, basically this role is the same as a view only role)