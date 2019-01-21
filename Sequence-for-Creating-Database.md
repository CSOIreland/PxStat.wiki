
# **Sequence for creating database**.
---------------------------
**1.** Create new DB and owner user with login.

<details><summary>Create new DB and owner user with login.</summary>
<p>
Create a new database:
 
![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database.png)

Name the Database and add an owner: 

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database2.png)

Click ok to continue once you have selected the database owner: 

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database3.png)

</p>
</details>
<br/>



**2.** Create user **`pxstat`** with login.

<details><summary>Create user **`pxstat`** with login</summary>
<p>

Create a new User 
![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database4.png)

Add user Pxstat and the DBO schema.
![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database5.png)

</p>
</details>
<br/>


**3.** Note : Add certificate to store on the Server first, if required?????????????????????????????????.

**4.** Manually create encryption keys on database as DB owner.

<details><summary>Manually create encryption keys on database as DB owner.</summary>
<p>

Use the Object Explorer to locate the database – 
 
•	Go to the Security tab 

•	Select the Always Encrypted Keys option 

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Encryption1.png)

</p>
</details>
<br/>



**5.** Run svn update on directory to ensure all files are up to date.
 
**6.** Change datamodel.sql to point to new database (eg. Pxstat.live). Do a global replace to change the pxstat.model database name to the new name.

**7.** Run datamodel.sql (Tables, Users, Database Roles).

**8.** Run powershell with DB owner credentials.
