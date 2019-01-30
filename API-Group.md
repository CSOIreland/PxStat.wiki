## Read
Reads the user Groups. If no GrpCode parameter is supplied then all Groups will be returned. If a GrpCode is supplied then only that Group will be returned

**Authentication:** `Windows` 

**Privilege :** `Admin`, `Power User`,`Moderator` 

**Method:** `PxStat.Security.Group_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `GrpCode`| String |  | Code to identify the Group|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`GrpCode`         | String |Code to identify the Group  |  
|`GrpName`         | String |Name of the Group  |  
|`GrpContactName`  | String |First and last name of the Group Contact  |  
|`GrpContactPhone` | String |Group Contact Phone number  |  
|`GrpContactEmail` | String |Group Contact email address  |  


## Create
Creates a new Group. Requires a valid Group Code, Group Name and Group Contact .User must be either an Administrator or a Power User. 

**Authentication:** `` 

**Privilege :** `` 

**Method:** ``

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|``|  |  |  |
|`` |  |  |  |
|`` |  |  |  |
|`` |  |  |  |
|`` |  |  |  |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |  |  |
|`` |  |  |
|`` |  |  |


## Update
Updates an existing Group entry.Requires a valid Group Code, Group Name and Group Contact. Group code must correspond to an existing Group. User must be either an Administrator or a Power User.


**Authentication:** `` 

**Privilege :** `` 

**Method:** ``

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|``|  |  |  |
|`` |  |  |  |
|`` |  |  |  |
|`` |  |  |  |
|`` |  |  |  |


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|``|   | |

## Delete
 Deletes an existing Group entry (Soft Delete). Requires a valid Group Code. Group code must correspond to an existing Group.User must be either an Administrator or a Power User. If the Group Code is used by any user then the Delete will be refused.

**Authentication:** `` 

**Privilege :** `` 

**Method:** ``

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| ``|  | | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| ``| String | |
| ``| String | |


