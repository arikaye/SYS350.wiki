### ESXI/vCenter Upgrade

**Upgrading to vCenter**
* got to the vCenter application manager via a web browser at https://vcenter-ip:5480
* log in with admin credentials
* go to update and select the version you wish to update to 6.7.0.47000
* apply the update (will take about 15-20 min)

**Updating EXSI Hosts with baseline**
* go to the home menu and select the update manager.
* go to the baseline tab and create a new baseline.
* select all the critical updates and for EXSI 6.7, then press complete.
**(Under each Nested host)**
* Go to upgrades
* assign the update baseline you just created
* press remediate to apply baseline.
* after a few minutes the upgrade will be applied to the Nested server.
* once done make sure to check compliance to make sure the update was applied successfully. 

 