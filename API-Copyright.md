## Read
Entry point to the API method - Reads Copyright. Return the list of entities that have been found.

**Authentication:** `Anonymous` 

**Privilege :** `None` 

**Method:** `PxStat.System.Settings.Copyright.Copyright_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CprCode` | Integer | null | Returns all entities from the Copyright Table.|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CprCode` | String | varchar(32) |
|`CprValue` | String  | varchar(256) |
|`CprUrl` | String  | varchar(2048) |

## Create
Entry point to the API method - Creates a new Copyright
 

**Authentication:** `Anonymous` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Settings.Copyright.Copyright_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CprCode`  | String | None | varchar(32) |
|`CprValue` | String | None | varchar(256) |
|`CprUrl`   | String | None | varchar(2048)|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CprCode`  | String | varchar(32)  |
|`CprValue` | String | varchar(256) |
|`CprUrl`   | String | varchar(2048) |



## Update
Entry point to the API method - Updates an existing copyright


**Authentication:** `Anonymous` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Settings.Copyright.Copyright_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CprCodeOld` | String  |  | varchar(32)  |
|`CprCodeNew` | String  |  | varchar(32) |
|`CprValue`   | String  |  | varchar(256) |
|`CprUrl`     | String  |  | varchar(2048) |



**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CprCodeNew` | String  | varchar(32)  |
|`CprValue`   | String  | varchar(256) |
|`CprUrl`     | String  | varchar(2048) |

## Delete
 Entry point to the API method - Deletes a Copyright

**Authentication:** `Anonymous` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Settings.Copyright.Copyright_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `CprCode`| String |  | varchar(32) |

**Return:** Message.




