## Read
Reads the groups for which the user has access. A CcnUsername is taken as a parameter.
If no CcnUsername is supplied then the assumption is the request is for the current user, i.e. the user prinicipal.

**Authentication:** `` 

**Privilege :** `` 

**Method:** ``

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `GrpCode`| String |  | Optional   |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`GrpCode`         |  |  |  |
|`GrpName`         |  |  |  |
|`GrpContactName`  |  |  |  |
|`GrpContactPhone` |  |  |  |
|`GrpContactEmail` |  |  |  |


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


