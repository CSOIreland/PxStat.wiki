[Home](Home) / [API](API) / [Account](API-Account)

### The API **Account** The Account APIs control the access to the application. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read- Details
</summary>

Reads Account - If a CcnUsername parameter is supplied then details for that user will be returned.

If not, then details for all users will be returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Security.Account_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null | AD User Name|
|`PrvCode` | String | null | AD Privilege Code|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CcnUsername` |string  |AD Account User Name|
|`PrvCode` | string | Code for user privilege |
|`PrvValue` | string | Privilege description |
|`CcnEmail` | string | Email of the account |
|`CcnName` | string | First and last names of user  |

</details>

<hr>

## Read Current
<details>
<summary>
Read Current - Details
</summary>

Reads the currently logged in user. If a Privilege Code `PrvCode `is supplied then the user will be returned only if that parameter the user has that privilege. If a User Name `CcnUsername `is supplied then details for that user will be returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Security.Account_API.ReadCurrent`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null | AD User Name|
|`PrvCode` | String |null  |Privilege Code |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CcnUsername` |string  |AD Account User Name  |
|`PrvCode` | string | Code for user privilege |
|`PrvValue` | string | Privilege description |
|`CcnEmail` | string | Email of the account |
|`CcnName` | string | First and last names of user  |
|`UserGroups` | Array [ Object] | Groups to which the user belongs |

`UserGroups`

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`GrpCode` |string  |Group Code  |
|`GrpName` | string | Group Name |
|`GccApproveFlag` | bool| true if the user is a Group Approver |

</details>

<hr>

## Read Current Access
<details>
<summary>
Read Current Access- Details
</summary>

Reads the currently logged in user similar to Read Current but in this case it doesn't return group membership information

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.Account_API.ReadCurrentAccess`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|No Parameters are defined|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CcnUsername` |string  |AD Account User Name|
|`PrvCode` | string | Code for User Privilege |
|`PrvValue` | string | Privilege Description |

</details>

<hr>

## Create
<details>
<summary>
Create - Details
</summary>


Creates an Account 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.Security.Account_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  |AD Account User Name|
|`PrvCode`     | String |  |Code for User Privilege|

**Return:** String with value of `success`

</details>

<hr>

## Update
<details>
<summary>
Update - Details
</summary>

Updates an Account

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Account_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  |AD Account User Name|
|`PrvCode`     | String |  |Code for User Privilege|

**Return:** String with value of `success`

</details>

<hr>

## Delete
<details>
<summary>
Delete - Details
</summary>

Deletes an Account

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Account_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  |AD Account User Name|

**Return:** String with value of `success`

</details>

<hr>

## Read Is Administrator
<details>
<summary>
Read Is Administrator - Details
</summary>

Tests if a user is an administrator.  If no CcnUsername is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Security.Account_API.ReadIsAdministrator`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account User Name|

**Return:** `true` or `false` 

</details>

<hr>

## Read Is Moderator
<details>
<summary>
Read Is Moderator - Details
</summary>

Tests if a user is a Moderator.  If no User Name `CcnUsername `is passed then the api will test the current User.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.Account_API.ReadIsModerator`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account User Name|

**Return:** `true` or `false` 

</details>

<hr>

## Read Is Power User
<details>
<summary>
Read Is Power User - Details
</summary>

Tests if a user is a power user. If no User Name `CcnUsername `is passed then the api will test the current User.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`   

**Method:** `PxStat.Security.Account_API.ReadIsPowerUser`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account User Name|

**Return:** `true` or `false` 

</details>

<hr>

## Read Is Registered
<details>
<summary>
Read Is Registered - Details
</summary>

Tests if a user is registered on the system. If no User Name `CcnUsername `is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.Account_API.ReadIsRegistered`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account User Name |

**Return:** `true` or `false` 

</details>

<hr>

## Read Is In AD
<details>
<summary>
Read Is In AD - Details
</summary>

Tests if a user is in Active Directory. If no User Name `CcnUsername `is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.Account_API.ReadIsInAD`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account User Name|

**Return:** `true` or `false` 

</details>

<hr>

## Read Is Approver
<details>
<summary>
Read Is Approver - Details
</summary>

Tests if a user is a Release Approver by they type of group membership and the group assigned to the Release. If no CcnUsername is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`   

**Method:** `PxStat.Security.Account_API.ReadIsApprover`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Int| |Release Code |
|`CcnUsername` | String | null |AD Account User Name|

**Return:** `true` or `false` 

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>