## Read
Reads a Keyword Release. 

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser` `Moderator`  

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode`  | Integer | 0 or empty | Release code |
|`KrlValue` | String  | null | KeywordRelease value  |

**Return:** `Array` [ `KeyWordRelease` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KrlCode`  | Integer  | KeywordRelease code  |
|`KrlValue`  | String| KeywordRelease value  |
|`KrlMandatoryFlag`  | Boolean| Indicates if it is a Mandatory Keyword  |
|`RlsCode`  | Integer  | Release Code  |


## Create
Creates a non-mandatory Release Keyword
 

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Keyword_Release.Keyword_Release_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode`   | Integer |  |   |
|`KrlValue`  | String  |  |   |


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KrlValue`  | String |   |
|`KrlMandatoryFlag` | Bit |   |
|`RlsCode`  | Integer |   |



## Update
Updates a Release Keyword


**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KrlCode`  | Integer  |  |  |
|`KrlValue` | String  |  |  |




**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KrlValue` | String  |  |


## Delete
Deletes a Release Keyword 

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `KrlCode`| Integer |  |   |

**Return:** 
| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`RlsCode`           | Integer  |  |
|`KrlMandatoryFlag`  | Bit  |  |
|`KrlCode`           | String  |  |



