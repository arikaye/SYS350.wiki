## Milestone 13 

### Sites & Services
* to create sites on the domain controller open up the sites & services directitory
* create all the sites by right clicking "sites" and clicking on "new site"
* create all the subnets and assign them to their appropriate site by right clicking on "subnets" and clicking on new subnets.
* ![image](https://user-images.githubusercontent.com/47860515/115608388-314ee880-a2b4-11eb-9776-b709712458ee.png)
* ![image](https://user-images.githubusercontent.com/47860515/115608643-8f7bcb80-a2b4-11eb-9afc-a6d1122810fd.png)

* Once all the sites are assigned their subnets to create the connection between them we need to add site links and site link bridges.
* right click on IP and create a 2 new site links. the first one will include all the other sites except Alaska. the second one will include Texas and Alaska.   
* ![image](https://user-images.githubusercontent.com/47860515/115609090-19c42f80-a2b5-11eb-9f4c-500650b34023.png)
* ![image](https://user-images.githubusercontent.com/47860515/115609184-39f3ee80-a2b5-11eb-9526-ba61553bc97e.png)
* Now we need to create a site link bridge between the two site links so that Vermont can connect to Alaska. 
* ![image](https://user-images.githubusercontent.com/47860515/115609436-86d7c500-a2b5-11eb-9a66-e9e745ee08e3.png)

### ADCS/ADFS
* On the domain controller go to "Add roles and Features" and select "active directory certificate services" and  on the ADFS DC install "Active directory federation services". no other features are required. procced to install.
* Next step is to create 2 new service accounts 
* ![image](https://user-images.githubusercontent.com/47860515/116153430-47461a00-a6b5-11eb-8b5b-2159bd9f3274.png)
* for the ADCS configuration select the following options in order 
* certificate Authority
* Enterprise CA
* root CA
* Create a new private key
* SHA256
* enter a name for the CA and the use the service account you created earlier
* 5 years
* database defaults are ok
* now press configure

**Templates**
* once installed go to the control panel -> admin tools -> certification authority right click it and press manage.

* duplicate the workstation authentication and give it a new name for the new certification certificate.
* Certification template
* ![image](https://user-images.githubusercontent.com/47860515/116152877-7c9e3800-a6b4-11eb-8442-17fad7dcced6.png)
* in the properties of your template.
* give domain controllers read & autoenroll permissions in the security tab
* In extensions, select application policies and add server authentication

* you now want to create a new group policy to enforce the certificate. 

* Generated certificates
* ![image](https://user-images.githubusercontent.com/47860515/116154620-e4558280-a6b6-11eb-9b7e-1ca09f44c1ce.png)


**Questions**
###### What else is installed and configured when setting up ADFS? How do you think this is leveraged?
* The Device registration Service (DRS) in included with the installation of ADFS, when a device is registered the AD will automatically create a objects for that device.

###### What is the purpose of Device Registration?
* Device registration is used to represent the relationship between a user, device and company.  

###### What is the KDC Root Key and how is it leveraged in ADFS?
* The KDC is the Key Distribution Service and the root key is the base key for it. The DC will use the root key and begin to generate Group Managed Service accounts passwords from it.

###### Why would you use a service account for ADFS and ADCS?
* It would be to protect the identify of a user as a signed certificate will have a thumb print of who signed it. 