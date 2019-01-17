![alt text](https://github.com/PC-Axis/PxStat/blob/master/CSO_Logo_.png)


# **Sequence for creating database**.
---------------------------
**1.** Create DB owner user with login.

**2.** Create pxstat user with login.

**3.** Manually create database as DB owner.

**4.** Manually create encryption keys on database as DB owner.

**5.** Run svn update on directory to ensure all files are up to date.
 
**6.** Change datamodel.sql to point to new database (eg. Pxstat.live). Do a global replace to change the pxstat.model database name to the new name. Remove encryption details from the TD_Matrix and TD_Data table details.

**7.** Remove encryption details from datamodel.sql file.

**8.** Run datamodel.sql (Tables, Users, Database Roles).

**9.** Run powershell with DB owner credentials.
