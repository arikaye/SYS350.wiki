### Reflections
**Milestone 1:** 
* The lab is going ok, managed to do a good chunk of the exsi set up, now all I need to do is create the VMs.
* For some reason the MGMT01 VM is unable to connect to the gateway yet AD can. going to ask for help troubleshooting.
* turns out the MGMT01 VM was set to automatic and needed to set to Manuel. The VM works fine now, it is able to connect to the internet and ping all other VMs.
* I am unsure if I made the the Nested-EXSI correctly. Going to ask and see if I can get help just checking my work, just to make sure I did everything right.
* Turns out I did everything correctly and have completed the lab.

**Milestone 2:**
* Aside from looking like a bumbling idiot in front of the professor, the lab went ok.
* There were a few small set backs like needing to restart the installation process due to an error and set up DNS on the windows server(might of been the cause of the first installation failing because it was not set up).
* had to remake the nested-EXSI vms and go into the console for each one and apply each of their static IP addresses. 

**Milestone 3:**
* while going thought the list of setting to change on a host profile, there were so many settings and configurations and I had no idea what many on them were for. It was no surprise that the first time I implemented a host profile it was rejected by the nested VMs. knowing me, I probably changed something I shouldn't have.
* Finally managed to create a host profile that didn't get rejected by the Nested VM. From what I remember from class, we only need to show that the VMs were compliant with the host profile in our submission. I can't put my finger on it but something feels off.

**Milestone 4:** 
* this Lab went by pretty smoothly, though there were some bumps when I didn't know witch Vmnic to choose, but it all turned out well.
* seems the only questions I had during this lab were technical questions in regards to which settings to pick during configuration. 

**Milestone 5:** 
* The lab went ok, Though there were a few minor hiccups that Taylor and I worked through. Apparently there were a few settings that needed to be changed and I took the role of Guinea pig.
* After finishing the lab I feel like I am overthinking the labs as I am constantly asking questions and I can't help but feel stupid.   

**Milestone 6:** 
* This lab went by ok, had a few hiccups here and there but all and all it went ok.
* realistically though, I think I may have over thought a couple of the steps in this lab. Looking back at some of the other notes I made on other labs, I am doing it a lot. I don't know if it is the way I think or if I just want to get it right, but I need to find a way to not think so much during a lab.

**Milestone 7 & 8:**
* Both the vMotion lab and the Site Recovery lab were completed without much issue.
* This time I didn't ask as many questions as I have in previous labs. Maybe due to the fact that I couldn't stop talking about practically anything, even started talking about Minecraft for a bit. Regardless, I am a bit more confidant in my ability to complete labs. 

**Milestone 9 & 10:** 
* After the lab changed due to unexpected errors, upgrading vCenter to 6.7.0.48000 was simple enough through the application manager. 
* the baseline upgrades were a different matter. Strangely at first, the baseline I created seemed to work on the first and third nested hosts, but it didn't work on the second one. While I managed to apply it, I still don't know why it was not able to be upgraded.
* The removal of the TrueNAS VM and the ISCI "parts" did go by relatively quickly. though I did have some issues finding where these "parts" were.
* I don't know if it is just me but the labs are becoming simpler in there tasks, though that dose not mean that they are getting easier. I am still asking a load of questions and a lot of them are confirmation and technical questions about certain aspects of the lab.   

**Milestone 11:** 
* The coding lab went by well, I should thank my previous experience in Sys480 for knowing how to install and create code in powerCLI.
* this lab I was definitely more independent than most of the other labs I have done, as in I knew what I was doing for the most part.   
* while working on the final while I have setup the basic prerequires for vCenterHA there are a handful of aspect that I think are part of the environment but I don't know if I can use them. 
* 1. vCenter HA recommends 3 ESXI servers. I don't know if I can use the three I currently have or if I need to create new ones.
* 2. In additon there are a few elements on the VMware docs that are conflicting.
* I think I have gotten to a point where I can use the setup wizard, but I still need to ask the professor about a couple of things before I proceed.  

**Milestone 12:** 
* The AD setup lab went by ok no issues there
* The wizard for  setting up HA will not pop up and I have no idea how to fix it. I setup an extra network incase it had to be on a different vswitch, I made sure to allow security settings to let any kind of traffic through and I added an NIC card to the network when everything else failed. 
* I feel like I am atrociously behind as the end of the semester is coming and I haven't even gotten past the requite part of the HA setup to allow the HA wizard to launch.


**Milestone 13:** 
* Still having trouble with signing the certificate but I was able to complete the sites and services lab, though I hope I did it correctly as part of me feels like I interpreted the deliverable wrong. 
* With help from Taylor, we were able to get VCHA up and running though it was hard to delete the vcenter VM and start the deployment process over gain. Now the next task is to learn about VCHA, what it provides to a network, and how it dose what it support to do at a high level.