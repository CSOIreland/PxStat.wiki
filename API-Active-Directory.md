[Home](Home) / [API](API) / [Active Directory](API-Active-Directory)

### The API **Active Directory** Active Directory APIs enable an interface to an Active Directory. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read - Details
</summary>

Reads Active Directory. Returns the entire Active Directory list if no User Name `CcnUsername `parameter is supplied Otherwise return the AD entry for the specified User.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.ActiveDirectory_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername`| String |  | AD User Name|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|CcnUsername |String  | AD User Name|
|CcnName|String   |First and Last Name of User |
|CcnEmail |String  | User's email address |

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>