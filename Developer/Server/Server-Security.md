[Home](Home) / [Developer](Developer) / [Security](Server-Security)

###  **Server Security** Summary and **web.config** configuration variables definitions. 

### Summary
PxStat uses Windows Authentication using an Active Directory (AD). Generally speaking, users are whitelisted on an Accounts table in the PxStat database. The user is only identified by AD username. It is assumed that collateral details (e.g. name, email, phone etc) are available in Active Directory. When the application needs user details, a call is also made to Active Directory and the AD specific data is bundled with the application data and returned to the API.

### AD Configuration
AD configuration is in web.config
* API_AD_DOMAIN - Active Directory Domain <p>
* API_AD_USERNAME - Active Directory username for accessing AD
* API_AD_PASSWORD - Active Directory password for accessing AD
* API_AD_ATTRIBUTE_USERNAME - The AD attribute used to denote username
* API_AD_ATTRIBUTE_EMAIL - The AD attribute used to denote email
* API_AD_ATTRIBUTE_FIRSTNAME - The AD attribute used to denote first name
* API_AD_ATTRIBUTE_LASTNAME - The AD attribute used to denote last name


<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>