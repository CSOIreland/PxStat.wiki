## Read
Read Privileges. If not PrvCode input parameter is supplied, it will result in all privileges being returned. 
Otherwise it returns the privilege corresponding to the PrvCode parameter

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Security.Privilege_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `PrvCode` | String|  |Privilege Code |

**Return:** `Array` [ `Privilege` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PrvCode` | String|Privilege Code|
|`PrvValue`| String|Privilege name|



