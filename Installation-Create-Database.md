# **Sequence for creating database**.
---------------------------
**1.** Create new DB and owner user with login.


<details><summary>Create new DB and owner user with login.</summary>
<p>
Create an Admin User account in Security/Logins.

[[/images/Installation-Create-Database/AdminUserLogin2.png]]


Create a new database:
 
[[/images/Installation-Create-Database/database.png]]



![alt text](https://github.com/PC-Axis/PxStat/blob/master/images/AdminUserLogin2.PNG)    
      
Name the Database and add an owner: 

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/NewDatabase1.PNG)

Click ok to continue once you have selected the database owner: 

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/NewDatabase2.PNG)

</p>
</details>
<br/>



**2.** Create user **`pxstat`** with login.

<details><summary>Create user `pxstat` with login</summary>
<p>

Create a new User 
![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database4.png)

Add user Pxstat and the DBO schema.
![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Database5.png)

</p>
</details>
<br/>


**3.** Note : Add certificate to store on the Server first, if required.

**4.** Manually create encryption keys on database as DB owner.

<details><summary>Manually create encryption keys on database as DB owner. 
<br/>
<br/>
This should be done locally on the server. To add the encryption to the database you will need to be logged into sql server and run SSMS (Sequel server Management Studio) as an  Administrator.

<br/>
<br/>
The TD_DATA/TDT_VALUE, TD_MATRIX/MTR_INPUT and TT_COMPARE_DATA/CDT_TDT_VALUE columns all need to be encrypted.
 </summary>
<p>

Use the Object Explorer to locate the database – 
 
•	Go to the Security tab 

•	Select the Always Encrypted Keys option 

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Encryption1.png)

•	Right-click and select New Column Master Key -  

•	Enter the name of the Master Key 

•	Specify Key store, (Windows Certificates Store in this case) for the current user or local machine certificate store, or the Azure Key Vault and then select a certificate from the list. You can even one by clicking the Generate certificate option. 

•	Click OK 

The above steps create a self-signed certificate and load it into the store. 

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Encryption2.png)

Now, we need to distribute the certificate to all the client machines by using the Export and Import Certificates method. 

•	Now, select New Column Encryption Keys.

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Encryption3.png)

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Encryption4.png)

Enter the name of the column encryption key 

•	Use the drop-down and select the Column Master Key 

•	Click OK 

•	Verify the Always Encrypted Keys 

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Encryption5.png)


</p>
</details>
<br/>

**5.** Run datamodel.sql. This will create `Tables`, `Users`, `Database Roles`.

**6.** Encrypt the columns in the Database
<details><summary>Encrypt the columns in the Database as DB owner.</summary>
<p>
We have successfully completed the configuration. Now, it’s time to apply the encryption settings to the column(s) by browsing the table and selecting the needed column(s) for encryption. 

•	Browse the Columns tab 

•	Right-click the column and select Encrypt Column 

•	Select the Encryption Type: Select either of the available options, since Always Encrypted supports two types of encryption: Randomized and Deterministic 

•	Use the drop-down, and select the Column Encryption Key, which is already tied with the Column Master Key 

•	Click Next


![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Encryption6.png)


![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Encryption7.png)

•	Click Next

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Encryption8.png)

•	Click default Proceed to finish radio button

![alt text](https://github.com/PC-Axis/PxStat/blob/master/Images/Encryption9.png)

•	Verify the summary of settings and click Finish
</p>
</details>
<br/>

**7.** Download the Repository files for your system.
 


**8.** Run powershell script as Administrator with DB owner credentials. This will load `Stored Procedures`, `Types`  and `Views`.







