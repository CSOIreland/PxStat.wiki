## Read
Reads Account - If a CcnUsername parameter is supplied then details for that user will be returned.

If not, then details for all users will be returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` `Power User` `Moderator`  

**Method:** `PxStat.Security.Account_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null | AD username |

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

**Authentication:** `` 

**Privilege :** `Administrator` `Power User` `Moderator`  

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
|`UserGroups` | Array of Group| Groups to which the user belongs |


UserGroups:

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`GccCode` |string  |Group code  |
|`GccName` | string | Group name |
|`GccApproveFlag` | bool| true if the user is a Group Approver |

## ReadCurrentAccess
Reads the currently logged in user similar to ReadCurrent but in this case it doesn't return group membership information

**Authentication:** `` 

**Privilege :** `Administrator` `Power User` `Moderator`  

**Method:** `PxStat.Security.Account_API.ReadCurrentAccess`

**Parameters:**
No Parameters are defined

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

**Privilege :** `Administrator` `Power User` 

**Method:** `PxStat.Security.Account_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  |AD Account username |
|`PrvCode`     | String |  |Code for user privilege|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |  |  |
|`` |  |  |
|`` |  |  |


## Update
Updates an Account

**Authentication:** `` 

**Privilege :** `` 

**Method:** `PxStat.Security.Account_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  | |
|`PrvCode`     | String |  | |


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|``|   | |

## Delete
Deletes an Account

**Authentication:** `` 

**Privilege :** `` 

**Method:** `PxStat.Security.Account_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| ``|  | | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| ``| String | |
| ``| String | |


## ReadIsAdministrator
Tests if a user is an administrator

**Authentication:** `` 

**Privilege :** `` 

**Method:** `PxStat.Security.Account_API.ReadIsAdministrator`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`` |  |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |   | |


## ReadIsModerator
Tests if a user is a Moderator

**Authentication:** `` 

**Privilege :** `` 

**Method:** `PxStat.Security.Account_API.ReadIsModerator`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`` |  |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |   | |


## ReadIsPowerUser
Tests if a user is a power user

**Authentication:** `` 

**Privilege :** `` 

**Method:** `PxStat.Security.Account_API.ReadIsPowerUser`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`` |  |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |   | |


## ReadIsRegistered
Tests if a user is registered on the system

**Authentication:** `` 

**Privilege :** `` 

**Method:** `PxStat.Security.Account_API.ReadIsRegistered`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`` |  |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |   | |


## ReadIsInAD
Tests if a user is in Active Directory

**Authentication:** `` 

**Privilege :** `` 

**Method:** `PxStat.Security.Account_API.ReadInAD`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`` |  |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |   | |