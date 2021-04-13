### Setting up Active Directitory.
* on DC01 promote the server to a domain controller and create a new forest(you will need to recreate the DNS lookups after the controller is established)

* create a new windows server (ADFS) with the ISO file and set it up like a normal AD (add all the nessacary roles and features). However when promoting ADFS to a domain controller you want to join it to an existing domain and you need admin credentials from DC01 to be able to join an extra controller. 

* ![image](https://user-images.githubusercontent.com/47860515/114480514-ad6c7080-9bd0-11eb-83c0-258a6cd99993.png)

* Once ADFS is joined to the domain, create two news users in Active Directory Users and Computers, make one of them a Domain-admin and the other a Domain-user (Ari-adm & Ari-user). 

* ![image](https://user-images.githubusercontent.com/47860515/114479852-4ef2c280-9bcf-11eb-8ea8-232572f5cf95.png)

* create two new security groups (vCenter-admin & vCenter-read-only). Apply Vcenter-admin to the admin user you just created and vCenter-read-only to the normal user.
* ![image](https://user-images.githubusercontent.com/47860515/114481164-038de380-9bd2-11eb-95c2-42c8463b7d4d.png)

**FSMO**
* you can change some of the major roles between the two controllers, and in a command prompt run "Netdom query fsmo" to check which rolls is assigned to which controller.
* (ON ADFS)
* To change the Domain Naming master rule go to Active directory domain and trusts and right click the entry of the the same name and pick "change active directory domain controller" then select ADFS
* Then go to Operations Master (in the same location as change active directory domain controller) and press change.
* To change the the Infrastructure master do the same process but in "Active Directory Users and Computers".
* After you changed both roles open up a command prompt and run "Netdom query fsmo". you should see that ADFS is currently running a few roles.
* ![image](https://user-images.githubusercontent.com/47860515/114480789-3c798880-9bd1-11eb-83e7-4fca6b831779.png)

**Linking AD to vCenter**
* In vCenter, go to menu -> administration-> configuration -> Active Directory Domain -> Join AD. enter the appropriate information to join vCenter to your new domain. After you join it restart the vCenter VM.
* ![image](https://user-images.githubusercontent.com/47860515/114481616-ed345780-9bd2-11eb-98ce-782086dc2d0e.png)

* Once the reboot is finished, go to Global Permissions (also located in administration), and add 2 new permissions (1 for each group). The user should be your new domain then in the search bar get the two groups (vCenter-admin & vCenter-read-only) and assign them the appropriate roles in vCenter. Also check off propagate to children.
* ![image](https://user-images.githubusercontent.com/47860515/114481974-b7dc3980-9bd3-11eb-9e51-0bf6a60cd372.png)
* ![image](https://user-images.githubusercontent.com/47860515/114482024-cfb3bd80-9bd3-11eb-8fb0-8226b4aee308.png)
* log out of vCenter and log back using the two new users you created earlier, their permissions should be relevant to the vCenter roles you assigned to them. 
* ![image](https://user-images.githubusercontent.com/47860515/114482246-418c0700-9bd4-11eb-8512-3f91dcb4998c.png)
* ![image](https://user-images.githubusercontent.com/47860515/114482375-7b5d0d80-9bd4-11eb-8520-1c92f57f96c9.png)

 