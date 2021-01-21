[Home](Home) / [Installation](Installation) / [Database Tier](Installation-of-Database-tier)

### The PxStat Application Data Base Tier Installation and set up.

Please read the [Requirements](Installation-Requirements) first.

### Create a SysAdmin user (`DB_SYS_ADMIN`) with SQL Server Authentication.

**N.B.** You can skip this step if you have already a SysAdmin user in your SQL Server instance.

The items selected in blue are optional depending on your organisation's password policy. 

![adminuser2](https://user-images.githubusercontent.com/5030226/60881864-884e0f80-a23e-11e9-96ce-99022886f3e5.png)

### Install the AlwaysEncrypted Certificate on the Server.

Check out the [Installation of Always Encrypted Certificate](Installation-of-Always-Encrypted-Certificate).

### Open Windows PowerShell. 

**N.B.** You must run Windows Powershell as **Administrator**.

![runadmin](https://user-images.githubusercontent.com/5030226/60881940-bcc1cb80-a23e-11e9-88cc-475996baa5da.png)

### Open the `/db/install.ps1` script in **Windows PowerShell** and execute it.
Follow the instruction on screen and provide the required information when prompted.
This will create the `Database`, `Data Model`, `User`, `Types`, `Views`, `Stored Procedures`, `Jobs`.

![image](https://user-images.githubusercontent.com/53212047/75798708-ddf79f00-5d6e-11ea-87ae-437ea2ffc229.png)

**N.B.** The above script created the application user `pxstat` with a random password for security reasons. Please change the password for the `pxstat` login using SSMS.

![image](https://user-images.githubusercontent.com/45821392/61066435-736baa80-a3fd-11e9-9308-0a72b0c7b422.png)

### Manually create Encryption Keys on the database as `SYS_ADMIN_USER`.

**N.B.** This should be done locally on the server. To add the encryption to the database you will need to be logged into the Sql Server box and run **SSMS** (SQL server Management Studio) as an  **Administrator**.

The `TD_DATA.TDT_VALUE` and `TD_MATRIX.MTR_INPUT` columns need to be encrypted.

Use the Object Explorer to locate the database:
* Go to the Security tab and select the Always Encrypted Keys option. 
* Right-click and select `New Column Master Key...`.

![encryption](https://user-images.githubusercontent.com/5030226/60882022-e67af280-a23e-11e9-948d-441982a5f855.png)

* Enter the name of the Column Master Key `CMK`.
* Set the **Key store** to `Windows Certificates Store - Local Machine` and then select your Always Encrypted SSL certificate from the list.

![masterkey](https://user-images.githubusercontent.com/5030226/60882036-f2ff4b00-a23e-11e9-811e-0021339379b6.png)

* Right-click and select `New Column Encryption Key...`.

![encryptionkey](https://user-images.githubusercontent.com/5030226/60882058-fb578600-a23e-11e9-9bc1-03e3efdd0844.png)

* Enter the name of the column encryption key `CEK_MTR_INPUT`.
* Use the drop-down and select the Column Master Key `CMK`.

![enckey1](https://user-images.githubusercontent.com/5030226/60882114-1b874500-a23f-11e9-848d-a157e42b35fb.png)

* Repeat the process above for the column encryption key `CEK_TDT_VALUE`.

![enckey2](https://user-images.githubusercontent.com/5030226/60882138-2641da00-a23f-11e9-950a-9734b9c45998.png)

* Verify the Always Encrypted Keys have been created.

![verify](https://user-images.githubusercontent.com/5030226/60882149-2cd05180-a23f-11e9-912e-56b5bfe07a62.png)

###  Encrypt the columns in the Database.
Encrypt the columns in the Database as `SYS_ADMIN_USER`.

Apply the encryption settings to the columns `TD_MATRIX.MTR_INPUT` and `TD_DATA.TDT_VALUE` by browsing the table and selecting the needed column(s) for encryption.

* Go to the table `TD_MATRIX`.
* Browse the Columns tab.
* Right-click the column `MTR_INPUT `and select Encrypt Column.

![encryptcolumn1](https://user-images.githubusercontent.com/5030226/60882184-407bb800-a23f-11e9-93db-d290c0817ecb.png)

* Tick the box next to the column you are encrypting.
* Set the **Encryption Type** to `Deterministic` (recommended over `Randomized`, unless you have a specific business case).
* Use the drop-down, and select the relevant Column Encryption Key, which is already tied with the Column Master Key. 

![mtr_input](https://user-images.githubusercontent.com/5030226/60882203-496c8980-a23f-11e9-8344-a00bf9f58c33.png)

* Repeat the process above for `TD_DATA.TDT_VALUE`.

![tdt_value](https://user-images.githubusercontent.com/5030226/60882220-538e8800-a23f-11e9-965f-0618f5da69d7.png)


