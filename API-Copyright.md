## Read
Entry point to the API method - Reads Copyright. Return the list of entities that have been found.

**Authentication:** `Anonymous` 

**Privilege :** `None` 

**Method:** `PxStat.System.Settings.Copyright.Copyright_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CprCode` | Integer | null | A code to describe the copyright owner of the statistical data |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CprCode`  | String  | A code to describe the copyright owner of the statistical data  |
|`CprValue` | String  | The name of the copyright entity  |
|`CprUrl`   | String  | The url address of the copyright entity |

## Create
Entry point to the API method - Creates a new Copyright
 

**Authentication:** `Anonymous` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Settings.Copyright.Copyright_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CprCode`  | String | None | A code to describe the copyright owner of the statistical data  |
|`CprValue` | String | None | The name of the copyright entity  |
|`CprUrl`   | String | None | The url address of the copyright entity |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CprCode`  | String | A code to describe the copyright owner of the statistical data  |
|`CprValue` | String | The name of the copyright entity  |
|`CprUrl`   | String | The url address of the copyright entity  |



## Update
Entry point to the API method - Updates an existing copyright


**Authentication:** `Anonymous` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Settings.Copyright.Copyright_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CprCodeOld` | String  |  | The original code to describe the copyright owner of the statistical data  |
|`CprCodeNew` | String  |  | The updated code to describe the copyright owner of the statistical data |
|`CprValue`   | String  |  | The name of the copyright entity |
|`CprUrl`     | String  |  | The url address of the copyright entity  |



**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CprCodeNew` | String  | A code to describe the copyright owner of the statistical data  |
|`CprValue`   | String  | The name of the copyright entity  |
|`CprUrl`     | String  | The url address of the copyright entity  |

## Delete
 Entry point to the API method - Deletes a Copyright

**Authentication:** `Anonymous` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Settings.Copyright.Copyright_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `CprCode`| String |  | A code to describe the copyright owner of the statistical data  |

**Return:** Message.




