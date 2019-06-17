## Read
Reads a Keyword Release. If no parameters are sent then all KeywordReleases will be returned. If only the KrlValue is sent then that KeywordRelease will be returned. If only the RlsCode is sent then all KeywordReleases for that RlsCode will be returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode`  | Integer | 0 or empty | Release code |
|`KrlCode` | String  | null | KeywordRelease value  |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KrlCode`  | Integer  | KeywordRelease code  |
|`KrlValue`  | String| KeywordRelease value  |
|`KrlMandatoryFlag`  | Boolean| Indicates if it is a Mandatory Keyword  |
|`RlsCode`  | Integer  | Release Code  |


## Create
Creates a non-mandatory Release Keyword
 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.System.Navigation.Keyword_Release.Keyword_Release_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode`   | Integer |  | Release code  |
|`KrlValue`  | String  |  | KeywordRelease value |

**Return:** String with value of `success` or error


## Update
Updates a Release Keyword


**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KrlCode`  | Integer  |  | KeywordRelease code |
|`KrlValue` | String  |  | KeywordRelease value |

**Return:** String with value of `success` or error


## Delete
Deletes a Release Keyword 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `KrlCode`| Integer |  | KeywordRelease code  |

**Return:** String with value of `success` or error 



