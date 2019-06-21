## Read
Reads Account - If a CcnUsername parameter is supplied then details for that user will be returned.

If not, then details for all users will be returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Security.Account_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null | AD username |
|`PrvCode` | String | null | AD PrvCode|

**Return:** `Array` [ `Account` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CcnUsername` |string  |AD Account username  |
|`PrvCode` | string | Code for user privilege |
|`PrvValue` | string | Privilege description |
|`CcnEmail` | string | Email of the account |
|`CcnName` | string | First and last names of user  |

<hr>

## ReadCurrent
Reads the currently logged in user. If a PrivilegeCode (PrvCode) is supplied then the user will be returned only if that parameter the user has that privilege. If a CcnUsername is supplied then details for that user will be returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Security.Account_API.ReadCurrent`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null | AD username |
|`PrvCode` | String |null  |Privilege Code |

**Return:** `Array` [ `Account` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CcnUsername` |string  |AD Account username  |
|`PrvCode` | string | Code for user privilege |
|`PrvValue` | string | Privilege description |
|`CcnEmail` | string | Email of the account |
|`CcnName` | string | First and last names of user  |
|`UserGroups` | Array ['Group'] | Groups to which the user belongs |


_UserGroups_

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`GrpCode` |string  |Group code  |
|`GrpName` | string | Group name |
|`GccApproveFlag` | bool| true if the user is a Group Approver |

<hr>

## ReadCurrentAccess
Reads the currently logged in user similar to ReadCurrent but in this case it doesn't return group membership information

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
|`CcnUsername` |string  |AD Account username  |
|`PrvCode` | string | Code for user privilege |
|`PrvValue` | string | Privilege description |

<hr>

## Create
Creates an Account 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.Security.Account_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  |AD Account username |
|`PrvCode`     | String |  |Code for user privilege|

**Return:** String with value of `success` or error

<hr>

## Update
Updates an Account

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Account_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  |AD Account username |
|`PrvCode`     | String |  |Code for user privilege|

**Return:** String with value of `success` or error

<hr>

## Delete
Deletes an Account

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Account_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  |AD Account username |

**Return:** String with value of `success` or error

## ReadIsAdministrator
Tests if a user is an administrator.  If no CcnUsername is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Security.Account_API.ReadIsAdministrator`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account username |

**Return:** `true` or `false` 

<hr>

## ReadIsModerator
Tests if a user is a Moderator.  If no CcnUsername is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.Account_API.ReadIsModerator`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account username |

**Return:** `true` or `false` 

<hr>

## ReadIsPowerUser
Tests if a user is a power user. If no CcnUsername is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`   

**Method:** `PxStat.Security.Account_API.ReadIsPowerUser`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account username |

**Return:** `true` or `false` 

<hr>

## ReadIsRegistered
Tests if a user is registered on the system. If no CcnUsername is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.Account_API.ReadIsRegistered`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account username |

**Return:** `true` or `false` 

<hr>

## ReadIsInAD
Tests if a user is in Active Directory. If no CcnUsername is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.Account_API.ReadIsInAD`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null |AD Account username |

**Return:** `true` or `false` 

<hr>

## ReadIsApprover
Tests if a user is a Release Approver by they type of group membership and the group assigned to the Release. If no CcnUsername is passed then the api will test the current user.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`   

**Method:** `PxStat.Security.Account_API.ReadIsApprover`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Int| |Release Code |
|`CcnUsername` | String | null |AD Account username |

**Return:** `true` or `false` 

<hr>