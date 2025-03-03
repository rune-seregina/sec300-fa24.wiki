**Determine the information assets and their priority for the given diagrams:** <br></br>
![image](https://github.com/user-attachments/assets/61c1de6a-3daa-4cdd-973b-4583d80a978f) <br></br>

* GSM
  * Connection from GSM to firewall
* Firewall 1
  * Connection from firewall to Server
  * Complex networks often require more than one firewall
* Apache/PHP Server
  * Handles users entering their username and passwords, login info could be intercepted if compromised.
  * Connection from server to internal firewall
* Firewall 2
  * Blocking unauthorized access 
  * Connection from firewall to Row DB
  * Connection from firewall to User DB
* Row DB
  * Specific way data is organized in a database system
  * Likely contains data that users wish to access but not information about user accounts
* User DB
  * Login information
  * Usernames
  * Passwords
<br></br>

**Priority:** <br></br>
  * Asset of absolute priority: passwords (4/5 impact assessment) <br></br>
Because of this, the User DB and connections from the Login Module to the User DB are priorities to protect this asset. <br></br>

* Secondary priority asset: usernames (1-2/5 depending on what we’re storing impact assessment) <br></br>
Same as the passwords: the User DB and connections from the Login Module to the User DB are priorities to protect this asset. 

