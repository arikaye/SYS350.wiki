### Domain Join Permissions/Schema Modifications
* First create a new group called "Help Desk" and add a non-admin user to it.
* ![image](https://user-images.githubusercontent.com/47860515/116155161-bae92680-a6b7-11eb-9537-4ce1ed4b829b.png)

* In active directory users and computers right click the domain and press delegate control.
* Select "Help Desk"
* Check off "join a computer to the domain" & Reset user password and force password change at next logon"
* Apply those changes.

* In the security tab in the domain properties
* Add Domain Users and press advanced settings
* Add Domain Users again and edit the permissions, set the permission to Deny and make sure the only item that is checked off is the Create Computer objects is checked off. press apply and you should be good. 
* (if a secondary deny entry is added press ok and reopen the advanced setting and change that entry to allow.)

* ![image](https://user-images.githubusercontent.com/47860515/116160581-4ebef080-a6c0-11eb-875e-3bd4be411115.png)

* ![image](https://user-images.githubusercontent.com/47860515/116160661-71e9a000-a6c0-11eb-8264-702935e73a37.png)
 