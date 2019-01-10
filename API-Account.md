## Read
Entry point to the API method - Reads Account

**Authentication:** `Windows` 

**Privilege :** `` 

**Method:** `PxStat.Security.Account_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` |String  |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |   | |

## ReadCurrent
Entry point to the API method - Reads the currently logged in user

**Authentication:** `` 

**Privilege :** `` 

**Method:** `PxStat.Security.Account_API.ReadCurrent`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`` | String |  | |
|`` | String |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |   | |


## ReadCurrentAccess
Entry point to the API method - Reads the currently logged in user similar to ReadCurrent but in this case it doesn't return group membership information

**Authentication:** `` 

**Privilege :** `` 

**Method:** `PxStat.Security.Account_API.ReadCurrentAccess`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`` |  |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |   | |

## Create
Entry point to the API method - Creates an Account 

**Authentication:** `` 

**Privilege :** `` 

**Method:** `PxStat.Security.Account_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String |  | |
|`PrvCode`     | String |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |  |  |
|`` |  |  |
|`` |  |  |


## Update
Entry point to the API method - Updates an Account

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
Entry point to the API method - Deletes an Account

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
Entry point to the API method - Tests if a user is an administrator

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
Entry point to the API method - Tests if a user is a Moderator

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
Entry point to the API method - Tests if a user is a power user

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
Entry point to the API method - Tests if a user is registered on the system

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
Entry point to the API method - Tests if a user is in Active Directory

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