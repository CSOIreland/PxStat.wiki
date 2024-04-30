[Home](Home) / [Update](Update) / [Client Code](Update-Server-code)

### How to update the Database to the [Latest Release](https://github.com/CSOIreland/PxStat/releases).

#### Link to the original Server Configuration Settings: [Server Code Original Configuration - .NET Framework 4.7.2](https://github.com/CSOIreland/PxStat/wiki/Update Database). 


#### Link to the original Server Configuration Settings: [Server Code Original Configuration - .NET Framework 4.7.2](https://github.com/CSOIreland/PxStat/wiki/Server-Code-Configuration-Original).        
  

**N.B.** Before doing any update, it is recommended that you take a full backup of your database.

Updating the Database is very straight forward. The process is fully automated by running only one **PowerShell** script.

### Log into your Database Server.
### Open Windows PowerShell. 

**N.B.** You must run Windows Powershell as **Administrator**.

![runadmin](https://user-images.githubusercontent.com/5030226/60881940-bcc1cb80-a23e-11e9-88cc-475996baa5da.png)

### Open the `/db/update.ps1` script in **Windows PowerShell** and execute it.
Follow the instructions on screen and provide the required information when prompted.
This will run all the cumulative scripts from your current version up to the latest one, in order to synch the `Data Model`, `Users`, `Types`, `Views`, `Stored Procedures`, `Jobs` and `Data`.

If any issues arise, just roll-back the environment using your backup and log an [Issue](https://github.com/CSOIreland/PxStat/issues) describing the problem.

### Migration. 
