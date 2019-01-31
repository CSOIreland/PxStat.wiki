## Read
Reads a Keyword Release. If no parameters are sent then all KeywordReleases will be returned. If only the KrlValue is sent then that KeywordRelease will be returned. If only the RlsCode is sent then all KeywordReleases for that RlsCode will be returned.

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
|`RlsCode`   | Integer |  | Release code  |
|`KrlValue`  | String  |  | KeywordRelease value |
|`KrlMandatoryFlag`  | Boolean |  | Indicates if it is a Mandatory Keyword |

**Return:** `success` or  `error` 


## Update
Updates a Release Keyword


**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser` 

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KrlCode`  | Integer  |  | KeywordRelease code |
|`KrlValue` | String  |  | KeywordRelease value |

**Return:** `success` or  `error` 


## Delete
Deletes a Release Keyword 

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser` 

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `KrlCode`| Integer |  | KeywordRelease code  |

**Return:** `success` or  `error` 



