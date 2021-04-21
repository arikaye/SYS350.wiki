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
* On the domain controller go to "Add roles and Features" and select "active directory certificate services" and  "Active directory federation services". no other features are required. procced to install.
* 



**Questions**
###### What else is installed and configured when setting up ADFS? How do you think this is leveraged?
* 
###### What is the purpose of Device Registration?
* 
###### What is the KDC Root Key and how is it leveraged in ADFS?
* 
###### Why would you use a service account for ADFS and ADCS?
* 