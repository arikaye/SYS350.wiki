## VCHA
**What it does**
* vCenter High Availability (VCHA), is a tool that can be integrated into several EXSI hosts. It provides failover protection against host and hardware failure which is achieved by the overall design of VCHA itself. VCHA is made up of three separate VMs/hosts: Active node, Passive node, and Witness Node, (it is best practice to setup VCHA across three separate EXSI hosts, but it is possible to put it on a single EXSI host).  

**Active Node**
* The primary system running the vCenter server. The active nodes' role is to replicate data to the Passive node. Also the current vCenter server host will become the active node during the HA setup process.

**Passive Node**
* A clone of the active node and constantly receives updates from it (also must be in sync with the active node). The passive node takes over when the active node goes down and failover occurs.

**Witness Node**
* Serves the role as something like a listener and mediator between the two other nodes. It provides protection against split decision scenarios being the tie breaker. basically it is used when the active and passive node can't communicate with each other.



![image](https://user-images.githubusercontent.com/47860515/116120967-20282200-a68e-11eb-85c4-6e7cdfb4a20e.png)


### Setup
* VCHA needs its own separate network and the port group to go along with it.(make sure all the security settings are set to "accept") 
* The vCenter host name can not have any capital letters otherwise it will not work and the wizard will not be able to be launched. (some versions of vCenter allow for the name to be changed and others do not and you need to deploy a new vCenter serve if that is the case.)
* There need to be a DNS service with forward and reverse lookup zones.   

* In vCenter go to configuration -> vCenter HA and start the setup wizard (if all the prerequires are there then it should launch)  

**HA wizard**
* The wizard setup is pretty standard for all the nodes, for part 1 select all correct the information for each node setup
* One thing to note is that the Active and Passive nodes need to be on both networks however the witness node only needs to be on the HA network(Check screenshots below for reference). 
* During the network configuration for the passive and witness nodes an message might appear noting that the active nod is using the same host. this is correct and you can proceed. 

* for part 2, each node must have a static IP address and they must have a different subnet than the rest of the network.
* everything should be good.

**Current Environment**
*(Note: All the values presented in the screenshots are the exact same as what you put into the wizard during the HA setup process)

##### Active Node
* ![image](https://user-images.githubusercontent.com/47860515/116788998-a96a9a80-aa7a-11eb-8594-fe3837089f1f.png)
* ![image](https://user-images.githubusercontent.com/47860515/116788970-8344fa80-aa7a-11eb-9647-bcff9b8d85f4.png)

##### Passive Node
* ![image](https://user-images.githubusercontent.com/47860515/116789040-ea62af00-aa7a-11eb-86da-f28d8f59805d.png)
* ![image](https://user-images.githubusercontent.com/47860515/116789061-05352380-aa7b-11eb-9498-1e9f924db615.png)

##### Witness Node
* ![image](https://user-images.githubusercontent.com/47860515/116789084-239b1f00-aa7b-11eb-959b-f2d15e518072.png)
* ![image](https://user-images.githubusercontent.com/47860515/116789112-37468580-aa7b-11eb-95b1-333a854ae678.png)

**Operation**
* Once the HA wizard has finished, the vCenter HA configuration setting will display all the relevant information about all the HA nodes and provide a way to test failover with the "Initiate Failover" button near the top right corner.
* ![image](https://user-images.githubusercontent.com/47860515/116789293-2cd8bb80-aa7c-11eb-86b8-f8a140e1de98.png)
* Before you start the failover make sure the force failover dialog box is not checked off and once you initiate failover the active node will go offline for a bit and the passive node will take over. Once the passive node takes over it will take the role of the active node and the active node will take the role of the passive node. until failover happens again the nodes will keep their roles.
* if you try to log in to vCenter before the failover process is completed go to there will be a loading screen say that failover is in progress.
* ![image](https://user-images.githubusercontent.com/47860515/116789778-93f76f80-aa7e-11eb-8319-9d6e642d06d8.png)
* after a little while the Active Node should failover to the passive node and vCenter will be back up and running properly with no dataloss.  

 