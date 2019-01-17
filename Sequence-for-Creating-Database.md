# **Sequence for creating database**.
---------------------------
Create DB owner user with login.

Create pxstat user with login.

Manually create database as DB owner.

Manually create encryption keys on database as DB owner.

Run svn update on directory to ensure all files are up to date.
 
Change datamodel.sql to point to new database (eg. Pxstat.live). Do a global replace to change the pxstat.model database name to the new name. Remove encryption details from the TD_Matrix and TD_Data table details.

Remove encryption details from datamodel.sql file.

Run datamodel.sql (Tables, Users, Database Roles).

Run powershell with DB owner credentials.
