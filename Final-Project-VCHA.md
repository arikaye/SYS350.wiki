## VCHA
**What it does**
* vCenter High Availability (VCHA), is a tool that can be integrated into several EXSI hosts. It provides failover protection against host and hardware failure which is achieved by the overall design of VCHA itself. VCHA is made up of three separate VMs/hosts: Active node, Passive node, and Witness Node, (it is best practice to setup VCHA across three separate EXSI hosts, but it is possible to put it on a single EXSI host).  

**Active Node**
* The primary system running the vCenter server. The active nodes' role is to replicate data to the Passive node.

**Passive Node**
* A clone of the active node and constantly receives updates from it (also must be in sync with the active node). The passive node takes over when the active node goes down and failover occurs.  

**Witness Node**
* Serves the role as something like a listener and mediator between the two other nodes. It provides protection against split decision scenarios being the tie breaker. basically it is used when the active and passive node can't communicate with each other.



![image](https://user-images.githubusercontent.com/47860515/116120967-20282200-a68e-11eb-85c4-6e7cdfb4a20e.png)


### Setup
* VCHA needs its own separate network and the port group to go along with it. 
* The vCenter host name can not have any capital letters otherwise it will not work and the wizard will not be able to be launched. (some versions of vCenter allow for the name to be changed and others do not and you need to deploy a new vCenter serve if that is the case.)
* There need to be a DNS service with forward and reverse lookup zones.   

* In vCenter go to configuration -> vCenter HA and start the setup wizard (if all the prerequires are there then it should launch)  

**HA wizard**
* The wizard setup is pretty standard for all the nodes, for part 1 select all correct the information for each node setup 
* During the network configuration for the passive and witness nodes an message might appear noting that the active nod is using the same host. this is correct and you can proceed. 

* for part 2, each node must have a static IP address and they must have a different subnet than the rest of the network.
* everything should be good.