## Read
Entry point to the API method - Reads Copyright. Return the list of entities that have been found.

**Authentication:** `Anonymous` 

**Privilege :** `None` 

**Method:** `PxStat.System.Settings.Copyright.Copyright_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CprCode` | Integer | null | A code to describe the copyright owner of the statistical data - varchar(32)|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CprCode`  | String  | A code to describe the copyright owner of the statistical data - varchar(32) |
|`CprValue` | String  | The name of the copyright entity - varchar(256) |
|`CprUrl`   | String  | The url address of the copyright entity - varchar(2048) |

## Create
Entry point to the API method - Creates a new Copyright
 

**Authentication:** `Anonymous` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Settings.Copyright.Copyright_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CprCode`  | String | None | A code to describe the copyright owner of the statistical data - varchar(32) |
|`CprValue` | String | None | The name of the copyright entity - varchar(256) |
|`CprUrl`   | String | None | The url address of the copyright entity - varchar(2048)|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CprCode`  | String | A code to describe the copyright owner of the statistical data - varchar(32)  |
|`CprValue` | String | The name of the copyright entity - varchar(256) |
|`CprUrl`   | String | The url address of the copyright entity - varchar(2048) |



## Update
Entry point to the API method - Updates an existing copyright


**Authentication:** `Anonymous` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Settings.Copyright.Copyright_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CprCodeOld` | String  |  | The original code to describe the copyright owner of the statistical data - varchar(32 |
|`CprCodeNew` | String  |  | The updated code to describe the copyright owner of the statistical data - varchar(32) |
|`CprValue`   | String  |  | The name of the copyright entity - varchar(256) |
|`CprUrl`     | String  |  | The url address of the copyright entity - varchar(2048) |



**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CprCodeNew` | String  | A code to describe the copyright owner of the statistical data -varchar(32)  |
|`CprValue`   | String  | The name of the copyright entity - varchar(256) |
|`CprUrl`     | String  | The url address of the copyright entity - varchar(2048) |

## Delete
 Entry point to the API method - Deletes a Copyright

**Authentication:** `Anonymous` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Settings.Copyright.Copyright_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `CprCode`| String |  | A code to describe the copyright owner of the statistical data - varchar(32) |

**Return:** Message.




