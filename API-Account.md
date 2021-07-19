[Home](Home) / [API](API) / [Account](API-Account)

## Read.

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

<hr>

## ReadCurrent.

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
|`GccApproveFlag` | bool| True if the user is a Group Approver |

<hr>

## ReadCurrentAccess.
Reads the currently logged in user similar to Read Current but in this case it doesn't return group membership information.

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

<hr>

## ReadCurrentWindowsAccess.
Reads the currently logged in user similar to Read Current but in this case it doesn't return group membership information.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.Account_API.ReadCurrentWindowsAccess`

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
|`CcnNotificationFlag` | Boolean | Notification Flag indicator |
|`CcnDisplayName` | string | AD Account Display Name |
|`CCcnEmail` | string | AD Account Email |
|`CcnId` | Int | AD Account ID |
|`CcAdFlag` | Boolean | AD Flag indicator |
|`CcnLockedFlag` | Boolean | Locked Flag indicator |
|`Lgn2Fa` | String | |

<hr>

## Create.

Creates an Account. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.Security.Account_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  |AD Account User Name|
|`PrvCode`     | String |  |Code for User Privilege|

**Return:** String with value of `success`

<hr>

## Create a non-Windows/AD remote account.

Creates a non-Windows/AD remote account. 

**Authentication:** `Windows`

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.Security.Account_API.CreateLocal`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnEmail` | String |  |Account Email/UserName|
|`CcnDisplayName` | String |  |Account Display Name|
|`PrvCode`     | String |  |Code for User Privilege|
|`CcnNotificationFlag`| bool |true  |Flag to allow email notifications for Workflow|
|`LngIsoCode`     | String |  |Language Iso Code|

**Return:** String with value of `success`

<hr>

## Create a Windows/AD remote account.

Creates a Windows/AD remote account. 

**Authentication:** `Windows` 

**Privilege :**  `Administrator` , `Power User` 

**Method:** `PxStat.Security.Account_API.CreateAD`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  |AD Account User Name|
|`PrvCode`     | String |  |Code for User Privilege|
|`CcnNotificationFlag`| bool |true  |Flag to allow email notifications for Workflow|
|`LngIsoCode`     | String |  |Language Iso Code|

**Return:** String with value of `success`

<hr>

## Update.

Updates an Account.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Account_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  |AD Account User Name|
|`PrvCode`     | String |  |Code for User Privilege|

**Return:** String with value of `success`

<hr>

## UpdateCurrent.

Updates a user's account to change email preferences for Workflow Notification. The username is taken automatically from the API call. 

**Authentication:** `Windows` 

**Privilege :** none 

**Method:** `PxStat.Security.Account_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnNotificationFlag`| bool |true  |Flag to allow email notifications for Workflow|

**Return:** String with value of `success`

<hr>



## Delete.

Deletes an Account.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Account_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  |AD Account User Name|

**Return:** String with value of `success`

<hr>

## ReadIsAdministrator.

Tests if a user is an administrator.  If no CcnUsername is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Security.Account_API.ReadIsAdministrator`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account User Name|

**Return:** `true` or `false` 

<hr>

## ReadIsModerator.

Tests if a user is a Moderator.  If no User Name `CcnUsername `is passed then the api will test the current User.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.Account_API.ReadIsModerator`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account User Name|

**Return:** `true` or `false` 

<hr>

## ReadIsPowerUser.

Tests if a user is a power user. If no User Name `CcnUsername `is passed then the api will test the current User.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`   

**Method:** `PxStat.Security.Account_API.ReadIsPowerUser`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account User Name|

**Return:** `true` or `false` 

<hr>

## ReadIsRegistered.

Tests if a user is registered on the system. If no User Name `CcnUsername `is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.Account_API.ReadIsRegistered`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account User Name |

**Return:** `true` or `false` 

<hr>

## ReadIsInAD.

Tests if a user is in Active Directory. If no User Name `CcnUsername `is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.Account_API.ReadIsInAD`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account User Name|

**Return:** `true` or `false` 

<hr>

## ReadIsApprover.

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
