## Read
Reads record(s) from the TD_Subject table

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Subject.Subject_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjCode` | String |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`SbjCode`  | String  |  |
|`SbjValue` | String  |  |

## Create
Inserts a new record into the TD_Subject table 

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Subject.Subject_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjValue` |  |  |  |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`SbjValue` | String |  |
|`userName` | String  |  |



## Update
Updates record(s) from the TD_Subject table

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Subject.Subject_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjCode`  | Integer   |  |  |
|`SbjValue` | String    |  |  |



**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`SbjCode`  | Integer  |  |
|`SbjValue` | String   |  |
|`userName` | String   |  |

## Delete
Deletes record(s) from the TD_Subject table

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Subject.Subject_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `SbjCode`| Integer |  |  |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `SbjCode`| Integer | |
| `userName`| String | |


