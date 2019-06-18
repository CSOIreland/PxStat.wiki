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

## ReadCurrentAccess
Reads the currently logged in user similar to ReadCurrent but in this case it doesn't return group membership information

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Security.Account_API.ReadCurrentAccess`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|No Parameters are defined|

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CcnUsername` |string  |AD Account username  |
|`PrvCode` | string | Code for user privilege |
|`PrvValue` | string | Privilege description |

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

**Return:** `success` or `error` 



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

**Return:** `success` or `error` 

## Delete
Deletes an Account

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Account_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  |AD Account username |

**Return:** `success` or `error` 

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

