### TrueNAS
**installing TrueNAS**
* On MGMT login to EXSI and upload the TrueNAS Iso file and create a new VM
* For operating system class select Linux then Linux other (64bit)
* In the initial settings add 6 50GB drives to the VM
* set to Nested-LAN
* In other VM option, set the boot options to boot to the Bios on startup.
* Turn on the VM and set to boot from the cd rom.
* Begin the installation process and reboot the box when done.

**configuring TrueNAS**
* Once TrueNAS is done installing and the box has been reset, you will be brought to the configuration interface.
* Set Static IP
* Set Default Route to the gateway
* set the DNS domain to the AD VM. (On AD add a static lookup for the VMs static IP you set.)
 
**Logging in** 
On MGMT login to TrueNAS via the static IP set using the root password set during the installation. process.


**Creating Storage-pools**
* In the TrueNAS GUI, go to Storage and select pools, Create 2 new pools (ISCSI and NFS) and add 3 drives to each.

**Creating ISCSI Shares**
* to create a ISCSI share, go to shares and then to ISCSI.
* go to  the wizard in the top right to start the creation.
* enter a name and under device select the ISCSI pool that was made earlier.
* for pool enter 0.0.0.0/0.
* leave the rest blank and then create the share.

**Creating NFS Shares**
* to create NFS shares go to shares and then to NFS and press add.
* set the file path to the NFS pool made earlier.
* make sure "all dirs" and "enabled" are checked off
*  under advanced settings, set Maproot User to root
* Press create.

**note**
* Under service in the TrueNAS, make sure ISCSI and NFS are turned on.

**setting up vSAN kernal connection with ISCSI**
* login to EXSI and go to the virtual switched and edit the security settings on the vSAN virtual switch to allow all.
* under each nested-host go to Storage Adaptors and add a new ISCSI software adaptor.
* Under network port binding set each ISCSI adaptor to the vSAN kernel.
* Under Dynamic Discovery add a new discovry with the IP of the TrueNAS VM.
* once all done press rescan storage, and if successful there will be a path under paths and under storage devices there will be TrueNAS listed.

**Creating Datastores**
* create a new VMFS datastore and link it to the TrueNAS ISCSI
* set the datastore to use all the storage space.
* once created the data store will be available under each nested-host.
* the NFS datastore is made differently
* create a new NFS datastore and select NFS 3
* under name and server, add the path to the NFS folder on the TrueNAS gui, and set the IP to the TrueNAS gui
* once complete select the NFS datastore and press "Mount Datastore to Additional Hosts and select the other 2 nested-hosts.   
 
