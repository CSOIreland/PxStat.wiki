## Read
Reads a Subject. If the SbjCode parameter is supplied then the Subject corresponding to that code will be returned. Otherwise all Subjects are returned.<p>
If the LngIsoCode parameter is supplied then the API will return the Subject name in that Language provided a translation exists. If no translation exists then the Subject name will be returned in the default Language of the Subject.

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser` 

**Method:** `PxStat.System.Navigation.Subject_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjCode` | Int| null | Subject code|
|`LngIsoCode` | String | null | ISO Language code|

**Return:** `Array` [ `Subject` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`SbjCode`  | Int|  |
|`SbjValue` | String  |  |
|`PrcCount` | Int | Count of Products attached to this Subject |

## Create
Inserts a new record into the TD_Subject table 

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Subject_API.Create`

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

**Method:** `PxStat.System.Navigation.Subject_API.Update`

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

**Method:** `PxStat.System.Navigation.Subject_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `SbjCode`| Integer |  |  |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `SbjCode`| Integer | |
| `userName`| String | |


