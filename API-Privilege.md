## Read
Reads a Privilege entity. Read Privileges. Null @PrvCode input parameter will result in all privileges being returned. 
-- Otherwise it returns the privilege corresponding to the @PrvCode

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator`

**Method:** `PxStat.Security.Privilege_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `PrvCode` | Integer |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PrvCode` | Integer  |  |


