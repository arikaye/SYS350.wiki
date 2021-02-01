## to get into cyber.local while in the viewportal
* go to \\foster-synology.cyber.local
* enter username 350guest and pass Sys350G! 

## milestones bare metals lab
**To log in to supermicr server**
* Champlain view portal
* go to https://super-ipmi6.cyber.local
* use username "cncs-sysadmin" and password from email



**importing a virtual CDROM image** 
 
![Capture](https://user-images.githubusercontent.com/47860515/92134609-b940ba80-edd7-11ea-9ede-a0cb93a23181.PNG) 
* the iso is \350-share\ESXI.iso
 
**installing ESXi 6.7x**
* go to iKVM/HTML5 and boot the box, then restart it
* open the keyboard and press f11 when to bring up blue setup box and select the CDROM.
* user name is root password is K with a ! 

**configuring the network on ESXI**
* go to configure management network and edit ip4 and name of the server
* set static ip
* to get to the page no is to go to the ip entered 192.168.3.16 and enter the username and password.

**to add 350-LAN and Cyber-WAN**
* go to networking and add virtual switches and port groups with the names 350-LAN and Cyber-WAN and link the matching names together.
* delete up link when setting up the virtual switch.

**to add vms(FW)**
* create isos directory in a datastore and download vyos and xubuntu from 480-share into it.
* go to create new virtual machine set the name to 350-fw6 then set settings to "linux","ESXi 6.5", "Debian 9" 
* store in a data store
* in specification: 
* memory: 1024 MB
* hard disk space: 8 GB(click on pull down arrow here and select Thin Provision)
* set network adapter 1 (eth0)to VM network
* add 2 more network adapters one for WAN and one for LAN.
* change the CD drive to the Vyos iso

**to configure the vyos VM**
* standard set up with defaults
* to set a static IP go into configure mode and enter 
(set interface Ethernet eth# address ###.###.###.###/24)
* to set a nat rule 
###### set nat source rule 10 outbound-interface eth0
###### set nat source rule 10 source address (eth1 interface address)
###### set nat source rule 10 translation address masquerade
* then set the DNS listening service
###### set service dns forwarding listen-address "eth1 address"
* will allow DNS forwarding on vyos
###### set service dns forwarding allow-from 10.0.17.0/24 
* set the system name-server 
###### set service name-server "room gateway address/cyberDNS"
* set the system dns forwarding system 
###### set service dns forwarding system
* creates a static route on the vyos to allow all connections to go though regardless of IP
###### set protocols static route 0.0.0.0/0 next-hop "room gateway address"



**xubuntu set-up**
* use default settings for initial configuration
* update the system when you can (in terminal: sudo apt upgrade)
* change the VM network interface to the LAN 
* edit wired connection and go to Ipv4
* enter the appropriate addresses for IP, gateway, and DNS
* go to routes and enter in the same thing.   
![image](https://user-images.githubusercontent.com/47860515/92762177-55326f00-f360-11ea-877e-723e4faa5bf6.png)

**AD set-up**
* Change the VM network interface to the LAN 
* Get the windows 10 server ISO and go through the installation process.
* Configure the network.
* ![image](https://user-images.githubusercontent.com/47860515/106503920-4164e200-6494-11eb-9b83-dfadd86b8ee1.png)

**Nested-EXSI**
* Download the nested EXSI 6.7 ova from https://www.virtuallyghetto.com/nested-virtualization/nested-esxi-virtual-appliance
* Create a new VM and select the create with OVA option and drag the OVA file into the file select box
* Go through the creation process like any other VM
* Under additional settings, input the Hostname, IP, Netmask, Gateway DNS, LAN-network, etc
* do this three times
  
