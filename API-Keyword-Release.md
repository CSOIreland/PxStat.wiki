## Read
Reads a Keyword Release. Optional parameters are KrlCode and RlsCode

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator`  

**Method:** `PxStat.System.Navigation.Keyword_Release.Keyword_Release_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode`  | Integer |  |  |
|`KrlValue` | String  |  |  |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KrlCode`  | Integer  |   |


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

**Method:** `PxStat.System.Navigation.Keyword_Release.Keyword_Release_API.Update`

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

**Method:** `PxStat.System.Navigation.Keyword_Release.Keyword_Release_API.Delete`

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



