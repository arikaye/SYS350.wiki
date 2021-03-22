### vMotion
**Creating a new VM**
* Log into Nested-EXSI-1 and create a new VM (TEST01). Assign a Linux operating system during the installation process. The rest of the setting can be the defaults.
* disk space should be 2GB on the 8GB datastore.

**DRS**
* Turn on DRS from the cluster settings and flicking the switch
* ![image](https://user-images.githubusercontent.com/47860515/112069117-a1494200-8b41-11eb-90b2-bc26d2522ee2.png)


**Moving from EXSI-1 to EXSI-2**
* Select the Migrate function 
* Select the Change both Resource and storage (in order to move everything)
* Select EXSI2 and then pick the 8GB datastore assigned to EXSI-2
* Network does not matter
* press finish. 

**Observations**
* VM console

      - The console during migration process the console was disconnected and I had to re-open the console after it finished migrating.    

* Power status

      - During the migration process the VM did not turn off.

* Cluster stats

      - The Total vMotion Migration is set to 0. Since the migration was done manually and not automatically the counter would not of gone up.
