## Read
Reads the user Groups. If no GrpCode parameter is supplied then all Groups will be returned. If a GrpCode is supplied then only that Group will be returned

**Authentication:** `Windows` 

**Privilege :** `Admin`, `Power User`,`Moderator` 

**Method:** `PxStat.Security.Group_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `GrpCode`| String |  | Code to identify the Group|

**Return:** `Array` [ `Group` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`GrpCode`         | String |Code to identify the Group  |  
|`GrpName`         | String |Name of the Group  |  
|`GrpContactName`  | String |First and last name of the Group Contact  |  
|`GrpContactPhone` | String |Group Contact Phone number  |  
|`GrpContactEmail` | String |Group Contact email address  |  
|`GrpUserCount` | Int|Number of users in the Group  |
|`GrpReleaseCount` | Int|Number of Releases assigned to the Group  |


## ReadAccess
Reads the user Groups to which a user has access. If no CcnUsername is supplied then it is assumed that the request is for the current user. If the user is a Power User or Admin, all groups are returned. Otherwise only the groups to which the user has been assigned are returned.

**Authentication:** `Windows` 

**Privilege :** `Admin`, `Power User`,`Moderator` 

**Method:** `PxStat.Security.Group_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `CcnUsername`| String |  | AD username|

**Return:** `Array` [ `Group` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`GrpCode`         | String |Code to identify the Group  |  
|`GrpName`         | String |Name of the Group  |  
|`GrpContactName`  | String |First and last name of the Group Contact  |  
|`GrpContactPhone` | String |Group Contact Phone number  |  
|`GrpContactEmail` | String |Group Contact email address  |  
|`GrpUserCount` | Int|Number of users in the Group  |
|`GrpReleaseCount` | Int|Number of Releases assigned to the Group  | 


## Create
Creates a new Group. Requires a valid Group Code, Group Name and Group Contact .User must be either an Administrator or a Power User. 

**Authentication:**  `Windows`

**Privilege :** `Admin` `Power User`

**Method:** `PxStat.Security.Group_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GrpCode`|String  |  |Unique code for the Group |
|`GrpName`|String  |  |Group Name  |
|`GrpContactName` |String  |null |Contact name for the Group  |
|`GrpContactPhone` |String  |null  |Phone number of Group contact  |
|`GrpContactEmail` |String  |null  |Email address of Group contact  |

**Return:** `success` or  `error` 



## Update
Updates an existing Group entry. To allow for changes to the GrpCode, two parameters are passed in, i.e. the old GrpCode and the new GrpCode. If the GrpCode is to be unchanged, then both of these parameters should hold the same value.


**Authentication:**  `Windows`

**Privilege :** `Admin` `Power User`

**Method:** `PxStat.Security.Group_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GrpCodeOld`|String  |  |Existing code for the Group |
|`GrpCodeNew`|String  |  |New code for the Group |
|`GrpName`|String  |  |Group Name  |
|`GrpContactName` |String  |null |Contact name for the Group  |
|`GrpContactPhone` |String  |null  |Phone number of Group contact  |
|`GrpContactEmail` |String  |null  |Email address of Group contact  |

**Return:** `success` or  `error` 

## Delete
 Deletes an existing Group entry (Soft Delete). Requires a valid Group Code. Group code must correspond to an existing Group.User must be either an Administrator or a Power User. If the Group Code is used by any user then the Delete will be refused.

**Authentication:**  `Windows`

**Privilege :** `Admin` `Power User`

**Method:** `PxStat.Security.Group_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GrpCode`|String  |  |Unique code for the Group |

**Return:** `success` or  `error` 



