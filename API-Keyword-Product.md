[Home](Home) / [API](API) / [Keyword Product](API-Keyword-Product)

### The API **Keyword Product** A Keyword Product is a search keyword, related to an individual product, that is used to enable searches. These APIs control the creation and reading of Keyword Products. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read - Details
</summary>

Reads product keywords. If all parameters are sent then all Keyword Products are returned. Otherwise the set will be restricted to Keyword Products that correspond to the parameter combination.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`   

**Method:** `PxStat.System.Navigation.Keyword_Product_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjCode`  | Integer | 0 or empty | Subject Code|
|`PrcCode`  | Integer | 0 or empty | Product Code |
|`KprCode`  | Integer | 0 or empty | Keyword Product Code|


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KprCode` | Integer  | Keyword Product Code|
|`KprValue` | String| Keyword Product Value|
|`KprMandatoryFlag` | Boolean| Denotes if this is a Mandatory Keyword |
|`SbjCode` | Integer  | Subject Code|
|`PrcCode` | Integer| Product Value|

</details>

<hr>

## Create
<details>
<summary>
Create - Details
</summary>

Creates a non-mandatory product keyword 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`    

**Method:** `PxStat.System.Navigation.Keyword_Product_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KprValue` | String  |  | Keyword Product Code|
|`PrcCode`  | Integer |  | Product Code |

**Return:** String with value of `success`

</details>

<hr>

## Update
<details>
<summary>
Update - Details
</summary>

Updates a product keyword.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Keyword_Product_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KprValue` | String |  | KeywordProduct Value|
|`KprCode`  | Integer |  | KeywordProduct Code |

**Return:** String with value of `success`

</details>

<hr>

## Delete
<details>
<summary>
Create - Details
</summary>

 Deletes a product keyword.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`   

**Method:** `PxStat.System.Navigation.Keyword_Product_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `KprCode`| Integer | | Keyword Product Code |

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>
