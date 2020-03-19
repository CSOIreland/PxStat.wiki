[Home](Home) / [Developer](Developer) / [Folder Structure](Server-Folder-Structure)

### PxStat Application **Server Side folders** and code files list, includes configuration and examples.


## 1. PxStat Project

The Root folder contains all files and folders that are needed to create service access point. The higher level folders are:

### **root/**

* Entities - This contains the core folders for the PxStat application and is discussed in more detail below.
* Logs - This folder is included as a placeholder for Log4Net logging files. The folder should be part of the project, however it is not necessary to insert any files here during development. After deployment, any Log4Net files will be deposited in this folder.
* Resources - This contains helper files for the application. These may be held in sub-folders as required
* Scripts - A number of scripts are required for certain processes, notably Log4Net. This folder is used to contain them.

### `\\PxStat\Entities`

The PxStat Project file with Project configurations.

### `\\PxStat\NuGet.config`

The PxStat Project file with Project NuGet Packages Manger configuration of location `packages.config`.

### `\\PxStat\packages.config`

The PxStat Project file with Project NuGet Packages Manger configurations (Packages references list).

### `\\PxStat\Static.config`

The PxStat Project file with Project

### `\\PxStat\Web.config`

The PxStat Project file with Project Web application configurations for `Development` Environment.

### `\\PxStat\Web.Live.config`

The PxStat Project file with Project Web application configurations for `Live` Environment.

###  `\\PxStat\Web.Test.config`

The PxStat Project file with Project Web application configurations for `Test` Environment.

###  `\\PxStat\Web.UAT.config`

The PxStat Project file with Project Web application configurations for `UAT` Environment.