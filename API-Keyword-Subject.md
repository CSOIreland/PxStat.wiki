## Read
Reads a subject keyword. If no parameters are sent then all KeywordSubjects will be returned. If only KsbCode is sent then that KeywordSubject will be returned. If only SbjCode is sent then all KeywordSubjects for that SbjCode will be returned.

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Keyword_Subject_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KsbCode` | Integer | 0 or empty | KeywordSubject code|
|`SbjCode` | Integer | 0 or empty | Subject code|


**Return:** `Array` [ `KeywordSubject` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KsbCode` | Integer  | KeywordSubject code |
|`KsbValue` | String| KeywrodSubject value |
|`KsbMandatoryFlag` | Boolean| Indicates if the keyword is mandatory |
|`SbjCode` | Integer  | Subject code |
|`SbjValue` | String| Subject value |


## Create
 Creates a non-mandatory Subject Keyword.Inserts a new record into the TD_Keyword_Subject table

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Keyword_Subject_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KsbValue` | String |  |  |
|`SbjCode`  | String |  |  |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KsbValue` | String  |  |
|`SbjCode`  | Integer |  |
|`KsbMandatoryFlag` | Bit |  |



## Update
Updates a subject keyword.

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Keyword_Subject_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KsbValue`| String  |  |  |
|`KsbCode` | Integer |  |  |



**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KsbCode`          | Integer  |  |
|`KsbValue`         | String   |  |
|`KsbMandatoryFlag` | Bit      |  |

## Delete
Deletes a subject keyword. Delete a record on the TD_Keyword_Subject table.

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Keyword_Subject_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `KsbCode`| Integer  | | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `KsbCode`| Integer | |



