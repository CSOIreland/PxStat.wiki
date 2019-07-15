[Home](Home) / [API](API) / [Privilege](API-Privilege)

### The API **Privilege** The Privilege APIs control user rights. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read - Details
</summary>

Read Privileges. If not Privilege Code `PrvCode `input parameter is supplied, it will result in all privileges being returned. 
Otherwise it returns the privilege corresponding to the Privilege Code `PrvCode `parameter

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.Security.Privilege_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `PrvCode` | String|  |Privilege Code |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PrvCode` | String|Privilege Code|
|`PrvValue`| String|Privilege Name|

</details>