## Read
<details>
<summary>
Read - Details
</summary>

Reads Active Directory. Returns the entire Active Directory list if no CcnUsername parameter is supplied Otherwise return the AD entry for the specified user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.ActiveDirectory_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername`| String |  | AD username |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|CcnUsername |String  | AD username |
|CcnName|String   |First and last name of user |
|CcnEmail |String  | User's email address |

</details>

<hr>