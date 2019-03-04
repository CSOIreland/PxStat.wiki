## Read
Reads Group Account. Both the GroupID and CcnUsername parameters are optional
If no parameters are sent, all data is returned. If just the GrpCode parameter is sent then all user/group combinations for that group are returned. If just the CcnUsername parameter is sent then all user/group combinations for that user are returned. If both parameters are sent, then the user/group combination for that user and group are returned, if it exists. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PXstat.Security.GroupAccount_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GrpCode`     | String  |null|Group Code |
|`CcnUsername` | String  |null|AD username |

**Return:** `Array` [ `GroupAccount` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CcnUsername` | String  |AD username |
|`GrpCode` | String  |Group Code |
|`GrpName` | String  |Name of the Group  |
|`GccApproverFlag` |Boolean|Indicates whether or not the user is a Release Approver for this Group  |
|`CcnEmail` | String  |User account email |
|`CcnName` | String  | Name of account holder |



## Create
Create the GroupAccount, i.e. creates a Group Membership.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PXstat.Security.GroupAccount_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GrpCode`            | String  |  |Group Code |
|`CcnUsername`        | String  |  |AD username |
|`GccApproveFlag`     | Boolean|  |Indicates whether or not the user is a Release Approver for this Group |


**Return:** `success` or   `error`



## Update
Updates a Group account entry, i.e. changes the value of the Approver Flag. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PXstat.Security.GroupAccount_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GrpCode`         | String  |  |Group Code |
|`CcnUsername`     | String  |  |AD username  |
|`GccApproveFlag`  | Bit     |  | Indicates whether or not the user is a Release Approver for this Group |



**Return:** `success` or  `error` 



## Delete
Deletes a username/group combination. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 


**Method:** `PXstat.Security.GroupAccount_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `GrpCode`    | String  | |Group Code |
| `CcnUsername`| String  | |AD username |

**Return:** `success` or `error`


