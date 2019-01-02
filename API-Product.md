## Read
Reads record(s) from the TD_Product table

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Product.Product_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjCode` | Integer  |  | |
|`PrcCode` | Integer  |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`SbjCode` | Integer  |  | 
|`PrcCode` | Integer  |  | 

## Create
Inserts a new record into the TD_Product table 

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Product.Product_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`PrcValue`  | String |  | |
|`SbjCode`   | Integer |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PSbjCodercValue` | String  |  |
|`SbjCode`         | Integer |  |
|`userName`        | String  |  |


## Update
Updates record(s) from the TD_Product table


**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Product.Product_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`PrcCode`  | Integer |  |  |
|`SbjCode`  | Integer |  |  |
|`PrcValue` | String |  |  |



**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PrcCode` | Integer   |  |
|`SbjCode` | Integer   |  |
|`PrcValue`| String    |  |
|`userName`| String    |  |

## Delete
 Deletes record(s) from the TD_Product table

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Product.Product_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `PrcCode`| Integer | | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `PrcCode`| String | |
| `userName`| String | |


