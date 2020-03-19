[Home](Home) / [Developer](Developer) / [Folder Structure](Server-Folder-Structure)

### PxStat Application **Server Side folders** .


## 1. PxStat Project

The Root folder contains all files and folders that are needed to create service access point. The higher level folders are:

### **root/**

* Entities - This contains the core folders for the PxStat application and is discussed in more detail below.
* Logs - This folder is included as a placeholder for Log4Net logging files. The folder should be part of the project, however it is not necessary to insert any files here during development. After deployment, any Log4Net files will be deposited in this folder.
* Resources - This contains helper files for the application. These may be held in sub-folders as required
* Scripts - A number of scripts are required for certain processes, notably Log4Net. This folder is used to contain them.

### `\\PxStat\Entities`
The Entities folder contains the files for the core operations of PxStat. These files are contained in folders separated by function. 
Generally speaking, a functional area folder in Entities is structured as follows:

* A BSO folder called "BSO". This contains the BSO (Business Object) files, with one file for each corresponding API function. So, for example, and API that enables Create, Read, Update and Delete will have a single BSO file for each of these functions.
* A DTO (Data Transfer Object) file. This file should be used to define DTOs.
* A VLD (Validation) file. This file should be used to contain the specific validations for the API
* An API file. This file is used to expose the API methods to the JSON-RPC calls.

The sub folders in Entities are:
* Build - used for creation and modification of Px and JSON-stat files
* Data - Contains a number of sub folders for data creation, retrieval and modification. These folders are described in their own sections
* Security - Contains a number of sub folders for Security functions. See under own section.
* System - Contains a number of sub folders for support functions. See under own section
* Template - Files for supporting the base functions for the BSO structure
* Workflow - Contains a number of sub folders for the Workflow process. See under own section.

### `\\PxStat\Entities\Data`
The sub folders in Data are:
* Classification - Used for reading and searching for Classifications (A Classification is defined as a non-time, non-statistic dimension of a statistical dataset)
* Compare - Used for the comparison of successive versions of datasets
* Cube - Used for reading dataset data and metadata
* Matrix - Used for uploading data and associated helper functions
* ReasonRelease - Used for associated notes for a Release
* Release - Used to associate a dataset with its publication status





