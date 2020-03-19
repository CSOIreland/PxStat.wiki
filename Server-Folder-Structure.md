[Home](Home) / [Developer](Developer) / [Folder Structure](Server-Folder-Structure)

### PxStat Application **Server Side folders** 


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

### `\\PxStat\Entities\Security`
Sub folders:
* Account - An Account defines a PxStat user. These functions create, read and modify user account details
* ActiveDirectory - For a PxStat installation, it is expected that user verification occurs in the Windows environment via Active Directory. These functions enable the application to check that this has occurred, and is also used to obtain general user details, e.g. email address, full name etc.
* Analytic - The Analytic functions gather and present statistics regarding user access, e.g. ip addresses, browser type etc
* Group - Functions for user groups. These may be defined by privileged users.
* GroupAccount - Functions for user membership of groups
* Logging - It is possible for Log4Net to store its logs on the database. When this option is enabled, these functions are used for reading the logging data
* Privilege - Functions to read and amend user privilege
* Trace - Functions to record user interaction with the system

### `\\PxStat\Entities\System`
Sub Folders:
* Navigation - A set of folders for functions that aid user navigation, search etc
* Notification - Functions for user communication
* Settings - Functions that enable a client to manage user and system settings

### `\\PxStat\Entities\System\Navigation`
Sub Folders:
* Alert - Creation and delivery of client alert messages
* AlertLanguage - Creates or updates a language alternative version of an alert
* Keyword - General functions for creating search keywords
* Keyword_Product - Functions for managing the keywords for Products
* Keyword_Release - Functions for managing the keywords for Releases
* Keyword_Subject - Functions for managing the keywords for Subjects
* Navigation - Functions for delivering client default views
* Product - Functions for managing PxStat Products
* ProductLanguage - Functions to manage language alternate versions of PxStat Products
* Subject - Functions for managing PxStat Subjects
* SubjectLanguage - Functions to manage language alternate versions of PxStat Subjects

### `\\PxStat\Entities\System\Notification`
Sub Folders:
* Email - Functions for creating and sending emails

### `\\PxStat\Entities\System\Settings`
Sub Folders:
* Copyright - Functions for managing Copyright data
* Format - Functions for managing Format (i.e. format of output data, etc)
* Frequency - Functions for retrieving the list of allowed Frequency from their configured value
* Language - Functions for managing Language settings
* Reason - Functions for managing Reason settings

### `\\PxStat\Entities\Workflow
Sub Folders:
* Comment - Functions for managing Workflow Comments
* Request - Function for reading Requests
* Workflow - General functions for reading Workflow information
* WorkflowRequest - Functions for managing Workflow Request
* WorkflowResponse - Functions for managing Workflow Responses
* WorkflowSignoff - Functions for managing Workflow Signoffs






