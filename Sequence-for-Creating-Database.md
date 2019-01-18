
# **Sequence for creating database**.
---------------------------
**1.** Create new DB and owner user with login.

<details><summary>Create new DB and owner user with login.</summary>
<p>
Create a new database:
 
![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database.png)

[
{}
{ "breakpoint": 500, "width": "300px", "height": "300px", "https://github.com/PC-Axis/PxStat/blob/master/Images/Database.png": 3 }
]
<img src="https://github.com/PC-Axis/PxStat/blob/master/Images/Database.png" width="2000" height="500">

[![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database.png)](https://github.com/PC-Axis/PxStat/blob/master/Images/Database.png)

Name the Database and add an owner: 

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database2.png)

Click ok to continue once you have selected the database owner: 

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database3.png)

Create a new User 
![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database4.png)

Add user Pxstat and the DBO schema.
![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database5.png)

</p>
</details>
<br/>



**2.** Create user **`pxstat`** with login.

**3.** Manually create database as DB owner.

**4.** Manually create encryption keys on database as DB owner.

**5.** Run svn update on directory to ensure all files are up to date.
 
**6.** Change datamodel.sql to point to new database (eg. Pxstat.live). Do a global replace to change the pxstat.model database name to the new name.

**7.** Run datamodel.sql (Tables, Users, Database Roles).

**8.** Run powershell with DB owner credentials.
