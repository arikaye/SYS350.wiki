### Vcenter

* get the vmwar-VCSA iso file and import it to the datastore

* change the CDROM setting in Xubuntu to point to that Iso file.

* In windows server, add DNS service to it and configure DNS

**in the terminal in Xubuntu**
* go to cd /media/Ari/Vmware VCSA/vcsa-ui-installer/lin64, type ./installer

**in the vcenter installer**
* basic start up for the installation, set to the second data store and check off thin provision
* config
![image](https://user-images.githubusercontent.com/47860515/93931398-bce7a300-fcec-11ea-9abc-b02ddb74bc79.png)
* check all setting then install
* after install continue with the configuration
* set synchronized time with EXSI
* in SSO configuration enter vsphere.local and set password
* go though everything and press ok

**once you are logged into Vcenter**
* Create a datastore called 480-ari
* then create a host in the new datastore
* host is super12.cyber.local & set root password
* use defaults for the rest

![image](https://user-images.githubusercontent.com/47860515/94049107-84a29c00-fda2-11ea-951c-23f16f8be2d8.png)

