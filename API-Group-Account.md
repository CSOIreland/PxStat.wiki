## Read
Reads Group Account. Both the GroupID and CcnUsername parameters are optional
If no parameters are sent, all data is returned. If just the GccCode parameter is sent then all user/group combinations for that group are returned. If just the CcnUsername parameter is sent then all user/group combinations for that user are returned. If both parameters are sent, then the user/group combination for that user and group are returned, if it exists. 

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PXstat.Security.GroupAccount_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GccCode`     | String  |  |Group Code |
|`CcnUsername` | String  |  |AD username |

**Return:** `Array` [ `GroupAccount` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CcnUsername` | String  |AD username |
|`GccCode` | String  |Group Code |
|`GccName` | String  |Name of the Group  |
|`GccApproverFlag` |Boolean|Indicates whether or not the user is a Release Approver for this Group  |
|`CcnEmail` | String  |User account email |
|`CcnName` | String  | Name of account holder |



## Create
Create the GroupAccount - and retrieve the newly created Id. First we must check if the GroupAccount exists already (we can't have duplicates). Power users or Administrators may not be group members. Entry point to the API method - Creates a Group Membership.

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PXstat.Security.GroupAccount_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GccCode`            | String  |  | |
|`CcnUsername`        | String  |  | |
|`GccApproveFlag`     | BIT |  | |



**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CcnUsernameAdder`     | String  |  |
|`CcnUsernameAddedUser` | String  |  |
|`GrpCode`              | String  |  |
|`GrpApproveFlag `      | BIT     |  |


## Update
Updates a Group account entry, i.e. changes the value of the Approver Flag. Entry point to the API method - Updates a Group Membership.

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PXstat.Security.GroupAccount_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GccCode`         | String  |  |  |
|`CcnUsername`     | String  |  |  |
|`GccApproveFlag`  | Bit     |  |  |



**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CcnUsernameUpdater`    | String   |  |
|`CcnUsernameUpdatedUser`| String   |  |
|`GrpCode`               | String   |  |
|`GrpApproveFlag`        | Integer  |  |

## Delete
 Entry point to the API method - Deletes a Copyright. Deletes a username/group combination, i.e. removes an entity from the TM_GROUP_ACCOUNT table. If no Group code is passed, then all GroupAccounts for the user are deleted

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 


**Method:** `PXstat.Security.GroupAccount_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `GccCode`    | String  | | |
| `CcnUsername`| String  | | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `CcnUsernameDeleter`    | String | |
| `CcnUsernameDeletedUser`| String | |
| `GrpCode`               | String | |

