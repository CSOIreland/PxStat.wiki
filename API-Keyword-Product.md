## Read
Reads product keywords

**Authentication:** `Windows` 

**Privilege :** `PowerUser`  

**Method:** `PxStat.System.Navigation.Keyword_Product_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`Sbjcode`  | Integer | 0 or empty | Subject Code|
|`PrcCode`  | Integer | 0 or empty | Product Code |
|`KprCode`  | Integer | 0 or empty | KeywordProduct Code |


**Return:** `Array` [ `KeywordProduct` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KprCode` | Integer  | KeywordProduct Code |
|`KprValue` | String| KeywordProduct Value |
|`KprMandatoryFlag` | Boolean| Denotes if this is a Mandatory Keyword |
|`SbjCode` | Integer  | Subject Code |
|`SbjValue` | String| Subject Value |


## Create
Creates a non-mandatory product keyword 

**Authentication:** `Windows` 

**Privilege :** `PowerUser`   

**Method:** `PxStat.System.Navigation.Keyword_Product_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KprValue` | String  |  | |
|`PrcCode`  | Integer |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KprValue`         | String  |  |
|`PrcCode`          | Integer |  |
|`KprMandatoryFlag` | Bit     |  |



## Update
Updates a product keyword. Update and retrieve the number of updated rows.

**Authentication:** `Windows` 

**Privilege :** `PowerUser`  

**Method:** `PxStat.System.Navigation.Keyword_Product_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KprValue` | String |  |  |
|`KprCode`  | Integer |  |  |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PrcCode`  | Integer |  |
|`SbjCode`  | Integer |  |
|`PrcValue` | String  |  |
|`userName` | String |  |



## Delete
 Deletes a product keyword. Deletes record(s) from the TD_Product table.

**Authentication:** `Windows` 

**Privilege :** `PowerUser`  

**Method:** `PxStat.System.Navigation.Keyword_Product_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `KprCode`| Integer | | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `PrcCode` | String | |
| `userName`| String | |


