### Setting up Active Directitory.
* on DC01 promote the server to a domain controller and create a new forest(you will need to recreate the DNS lookups after the controller is established)

* create a new windows server (ADFS) with the ISO file and set it up like a normal AD (add all the nessacary roles and features). However when promoting ADFS to a domain controller you want to join it to an existing domain and you need admin credentials from DC01 to be able to join an extra controller. 

* Once ADFS is joined to the domain, create two news users in Active Directory Users and Computers, make one of them a Domain-admin and the other a Domain-user(Ari-adm & Ari-user).   