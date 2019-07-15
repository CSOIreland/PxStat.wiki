[Home](Home) / [API](API) / [Group Account](API-Group-Account)

### The API **Group Account** Group Account APIs control user membership of Groups. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read - Details
</summary>

Reads Group Account. Both the `GroupID `and `CcnUsername` parameters are optional
If no parameters are sent, all data is returned. If just the `GrpCode `parameter is sent then all User/Group combinations for that group are returned. If just the `CcnUsername `parameter is sent then all user/group combinations for that user are returned. If both parameters are sent, then the user/group combination for that User and Group are returned, if it exists. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PXstat.Security.GroupAccount_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GrpCode`     | String  |null|Group Code |
|`CcnUsername` | String  |null|AD User Name |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CcnUsername` | String  |AD User Name|
|`GrpCode` | String  |Group Code |
|`GrpName` | String  |Name of the Group  |
|`GccApproverFlag` |Boolean|Indicates whether or not the user is a Release Approver for this Group  |

</details>

<hr>

## Create
<details>
<summary>
Create - Details
</summary>

Create the GroupAccount, i.e. creates a Group Membership.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PXstat.Security.GroupAccount_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GrpCode`            | String  |  |Group Code |
|`CcnUsername`        | String  |  |AD User Name|
|`GccApproveFlag`     | Boolean|  |Indicates whether or not the user is a Release Approver for this Group |

**Return:** String with value of `success`

</details>

<hr>

## Update
<details>
<summary>
Update - Details
</summary>

Updates a Group account entry, i.e. changes the value of the Approver Flag. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PXstat.Security.GroupAccount_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GrpCode`         | String  |  |Group Code |
|`CcnUsername`     | String  |  |AD User Name|
|`GccApproveFlag`  | Boolean|  | Indicates whether or not the user is a Release Approver for this Group |

**Return:** String with value of `success`

</details>

<hr>

## Delete
<details>
<summary>
Delete - Details
</summary>

Deletes a username/group combination. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 


**Method:** `PXstat.Security.GroupAccount_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `GrpCode`    | String  | |Group Code |
| `CcnUsername`| String  | |AD User Name|

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>