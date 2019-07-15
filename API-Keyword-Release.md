[Home](Home) / [API](API) / [Keyword Release](API-Keyword-Release)

### The API **Keyword Release** 	A Keyword Release is a search keyword, related to an individual Release, that is used to enable searches. These APIs control the creation and reading of Keyword Releases. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read - Details
</summary>

Reads a Keyword Release. If no parameters are sent then all Keyword Releases will be returned. If only the Keyword Release Value `KrlValue` is sent then that Keyword Release will be returned. If only the Release Code `RlsCode` is sent then all Keyword Releases for that `RlsCode` will be returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.System.Navigation.Keyword_Release_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode`  | Integer | 0 or empty | Release Code |
|`KrlCode` | String  | null | Keyword Release Value  |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KrlCode`  | Integer  | Keyword Release Code  |
|`KrlValue`  | String| Keyword Release Value  |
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
|`RlsCode`   | Integer |  | Release Code  |
|`KrlValue`  | String  |  | Keyword Release Value |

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
|`KrlCode`  | Integer  |  | Keyword Release Code |
|`KrlValue` | String  |  | Keyword Release Value |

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
| `KrlCode`| Integer |  | Keyword Release Code  |

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>