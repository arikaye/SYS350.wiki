### Vcenter

* get the vmwar-VCSA iso file and import it to the datastore

* change the CDROM setting in Xubuntu to point to that Iso file.

* In windows server, add DNS service to it 

* configure DNS and add forward lookup record.

* Have Xubuntu wired connection point to the new DNS server.

* check with Nslookup and type only the name of the forward lookup. 

**in the terminal in Xubuntu**
* go to cd /media/Ari/Vmware VCSA/vcsa-ui-installer/lin64, type ./installer

**in the vcenter installer**
* use the defaults for the installation, set to the second data store and check off thin provision. 
* config
![image](https://user-images.githubusercontent.com/47860515/107294969-7052f900-6a3c-11eb-8252-6bcde03d0111.png)
* check all setting then install
* after install continue with the configuration

**stage 2 of install**
* set synchronized time with EXSI
* in SSO configuration enter vsphere.local and set password
![image](https://user-images.githubusercontent.com/47860515/107297475-6f709600-6a41-11eb-8077-bae325efc72f.png)
* go though everything and press ok

**once you are logged into Vcenter**
* https://10.0.17.3
* Create a datastore called (data-ari)
* then create a host in the new datastore
* host is super6.cyber.local & set root password
* use defaults for the rest

![image](https://user-images.githubusercontent.com/47860515/94049107-84a29c00-fda2-11ea-951c-23f16f8be2d8.png)

* create a new cluster called (cluster-ari)
* create a new named-admin (called ari)
* in menu -> administration -> users & groups -> new user
* elevate to Administrator ->groups ->administrators ->add members