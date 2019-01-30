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
|`KprCode`  | Integer | 0 or empty | KeywordProduct code|


**Return:** `Array` [ `KeywordProduct` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KprCode` | Integer  | KeywordProduct code|
|`KprValue` | String| KeywordProduct value|
|`KprMandatoryFlag` | Boolean| Denotes if this is a Mandatory Keyword |
|`SbjCode` | Integer  | Subject code|
|`SbjValue` | String| Subject value|


## Create
Creates a non-mandatory product keyword 

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser`   

**Method:** `PxStat.System.Navigation.Keyword_Product_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KprValue` | String  |  | KeywordProduct code|
|`PrcCode`  | Integer |  | Product code |

**Return:** `success` or  `error` 




## Update
Updates a product keyword.

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser`  

**Method:** `PxStat.System.Navigation.Keyword_Product_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KprValue` | String |  | KeywordProduct value|
|`KprCode`  | Integer |  | KeywordProduct code |

**Return:** `success` or  `error` 




## Delete
 Deletes a product keyword.

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser`  

**Method:** `PxStat.System.Navigation.Keyword_Product_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `KprCode`| Integer | | KeywordProduct code |

**Return:** `success` or  `error` 




