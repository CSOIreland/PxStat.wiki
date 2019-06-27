## Read
<details>
<summary>
Read - Details
</summary>

Reads a Keyword Release. If no parameters are sent then all KeywordReleases will be returned. If only the KrlValue is sent then that KeywordRelease will be returned. If only the RlsCode is sent then all KeywordReleases for that RlsCode will be returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode`  | Integer | 0 or empty | Release code |
|`KrlCode` | String  | null | Keyword Release value  |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KrlCode`  | Integer  | Keyword Release code  |
|`KrlValue`  | String| Keyword Release value  |
|`KrlMandatoryFlag`  | Boolean| Indicates if it is a Mandatory Keyword  |
|`RlsCode`  | Integer  | Release Code  |

</details>

<hr>

## Create
<details>
<summary>
Create - Details
</summary>

Creates a non-mandatory Release Keyword
 
**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode`   | Integer |  | Release code  |
|`KrlValue`  | String  |  | Keyword Release value |

**Return:** String with value of `success`

</details>

<hr>

## Update
<details>
<summary>
Update - Details
</summary>

Updates a Release Keyword

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KrlCode`  | Integer  |  | Keyword Release code |
|`KrlValue` | String  |  | Keyword Release value |

**Return:** String with value of `success`

</details>

<hr>

## Delete
<details>
<summary>
Delete - Details
</summary>

Deletes a Release Keyword 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `KrlCode`| Integer |  | Keyword Release code  |

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#read">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>