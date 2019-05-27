The present documentation is based on  **SQL Server 2016 (Standard Edition)** and **SQL Server Management Studio v.17.4**
 
### Create a SysAdmin user (`DB_SYS_ADMIN`) with SQL Server Authentication.

The items selected in blue are optional depending on your organisations password policy. 

[[/images/Installation-Create-Database/adminuser2.png]]

### Create a new database (`pxstat.test`)

[[/images/Installation-Create-Database/database.png]]

[[/images/Installation-Create-Database/newdatabase.png]]

### Create a user (`pxstat`) with SQL Server authentication.
These are the credentials you will need to reference in the `Web.config` file of the Server Side application.

### Create a Login with passwords for user `pxstat`

[[/images/Installation-Create-Database/pxstat.png]]

### Add the user to the database `pxstat.test`

[[/images/Installation-Create-Database/adduser.png]]

[[/images/Installation-Create-Database/userdetails.png]]

### Install the AlwaysEncrypted SSL Certificate on the Server

[[Installation-of-OpenSSL-Certificate]]

### Manually create Encryption Keys on the database as `SYS_ADMIN_USER`

**N.B.** This should be done locally on the server. To add the encryption to the database you will need to be logged into the Sql Server box and run **SSMS** (SQL server Management Studio) as an  **Administrator**.

The `TD_DATA/TDT_VALUE` and `TD_MATRIX/MTR_INPUT` columns need to be encrypted.

Use the Object Explorer to locate the database:
* Go to the Security tab and select the Always Encrypted Keys option 
* Right-click and select New Column Master Key

[[/images/Installation-Create-Database/encryption.png]]

* Enter the name of the Column Master Key (`CMK`) - Set the Key Store to` Local Machine`

[[/images/Installation-Create-Database/masterkey.png]]

* Specify Key store, (Windows Certificates Store in this case) for the local machine certificate store and then select your AlwaysEncrypted SSL certificate from the list

[[/images/Installation-Create-Database/encryptionkey.png]]

* Select New Column Encryption Keys
* Enter the name of the column encryption key (`CEK_MTR_INPUT`, `CEK_TDT_VALUE`)
* Use the drop-down and select the Column Master Key (`CMK`)

[[/images/Installation-Create-Database/enckey1.png]]

[[/images/Installation-Create-Database/enckey2.png]]

* Verify the Always Encrypted Keys have been created

[[/images/Installation-Create-Database/verify.png]]

###  Run `datamodel.sql` in SSMS (SQL server Management Studio) against the database as `SYS_ADMIN_USER`.
This will create `Tables`, `Users` and `Database Roles` objects in the database.

###  Encrypt the columns in the Database
Encrypt the columns in the Database as `SYS_ADMIN_USER`.

Apply the encryption settings to the column(s) by browsing the table and selecting the needed column(s) for encryption. 
* Browse the Columns tab 
* Right-click the column and select Encrypt Column . Repeat for the `TD_DATA/TDT_VALUE` column and `TD_MATRIX/MTR_INPUT` column

[[/images/Installation-Create-Database/encryptcolumn1.png]]

* Tick the box next to the column you are encrypting. 
* Set the Encryption Type to **Deterministic** from the options. 
* Use the drop-down, and select the relevant Column Encryption Key, which is already tied with the Column Master Key 

[[/images/Installation-Create-Database/mtr_input.png]]

[[/images/Installation-Create-Database/tdt_value.png]]

### Run **Windows PowerShell** script as Administrator. 

[[/images/Installation-Create-Database/runadmin.png]]

### Open the `Deploy.ps1` script in **Windows PowerShell** and execute it.
**N.B.** User the `DB_SYS_ADMIN `as Username/Password when prompted.
This will create the `Stored Procedures`, `Types`  and `Views` objects in the database.

[[/images/Installation-Create-Database/rundeploy.png]]




