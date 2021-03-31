### removing TrueNAS
Removing:  
* storage -> datacenters 
* VMkernals 
* software adaptors
* Then: Delete virtual machine

**First**
* log into each nested host through the MGMT VM


**On each nested host**
* Under port groups remove the VSans port group
* Under VMkernals NIC remove the VSans adaptor
* Go to storage and remove the NFS Datastore
* Go to Adaptors and disable the ISCI software adaptor then proceed to reboot host (this will remove the ISCI datastore)

**After**
* From the Host EXSI server delete the TrueNAS VM 