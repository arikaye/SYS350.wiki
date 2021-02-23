### Clusters/Distributed Networking

**Adding Distributed switch & port groups**
* right click on the datacenter and click "add distributed switch"
* give the switch a name and one uplink
* uncheck default port group port

* to add the distributed port groups go to the new switch you just made and right click it then select add distributed port group.
* give the port group a name and set the port to VLAN and give it a vlan id number.



Created these VLANs on a new Distributed switch.
###### VLAN 5 - Storage
###### VLAN 10 - Servers
###### VLAN 20 - ESXI Management
###### VLAN 40 - Guest
###### VLAN 60 - DMZ

* to add the hosts to the switch right click the switch and click add & manage hosts
* pick all 3 nested hosts 
* when assigning host to the switch select the unused vmnic to avoid affecting the active nic.
* move past the rest of the configuration setting and press ok.


* when removing the hosts from the switch, go back to add & manage hosts but select remove hosts.

* With this setup of VLANs, different "roles" in the network each have there own VLAN to work from and one can provide security to who is allowed into these VLANs based on its value in the network. For example, Users in the Guest VLAN would not be able to get access to the Servers or Storage VLAN. 

**"Static Binding" vs "Ephemeral Binding"**
* A Static Binding is a staticly assigned port for port groups, this binding will not change as it reserves it for only that port group, guaranteeing connectivity. Ephemeral Binding is a binding that is assigned to the port group when the VM is powered on, and changes every time after a shut down or reboot. Ephemeral Binding is great for recovery purposes as it provides ways to bypass vCenter server, allowing access for when it is down. Static Bindings should used on the ESXI Management, Guests, DMZ, and Servers Vlans, and the Ephemeral Bindings, should only be used on the Storage Vlan as it is essential for data recovery if Vcenter should go down.


**Editing VMKernels**
* On each nested box, got to configure -> VMkernal adapters.
* Add 2 adaptors "vMotion" (10.0.17.3X) and "Vsans" (10.0.17.4x) with the services enabled with the corresponding services
* these two vKernels will be on Vswitch0 as it is in use.


