[Home](Home) / [API](API) / [Product](API-Product)

### The API **Product** APIs to control creation, reading, updating and deleting of Products. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read  - Details
</summary>

Reads Products. If neither Subject Code `SbjCode` nor Product Code `PrcCode` are supplied then all Products will be returned. If either or both of these parameters are supplied then the products corresponding to these codes will be returned.<p>
If ISO Language Code `LngIsoCode` is supplied then the API will return a translation of the product and subject names if they exist. If there is no translation available then the API will return product and subject names in the default language of that Product.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Product_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjCode`| Integer | 0 or empty |Subject Code |
|`PrcCode`| Integer | 0 or empty |Product Code |
|`LngIsoCode`| String| null |ISO Language Code |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PrcCode` | Integer  | Product Code | 
|`PrcValue` | String| Product Name | 
|`SbjCode` | Integer  | Subject Code | 
|`PrcReleaseCount` | Integer  | Count of live Releases featuring this Product | 

</details>

<hr>

## Create
<details>
<summary>
Create - Details
</summary>

Creates a new Product

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.System.Navigation.Product_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`PrcValue`  | String |  | Product Name |
|`SbjCode`   | Integer |  | Subject Code of the Product|

**Return:** String with value of `success`

</details>

<hr>

## Update
<details>
<summary>
Update - Details
</summary>

Updates a Product. If ISO Language Code `LngIsoCode` is supplied and if this Language is different from the current Product Language then it is assumed that we are adding or updating a translation of the Product name to the alternative Language. If ISO Language Code `LngIsoCode` is not supplied then any update of Product name will be in the Product's default Language.


**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Product_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`PrcCode`  | Integer |  | Product Code |
|`SbjCode`  | Integer |  | Subject Code |
|`PrcValue` | String |  | Product Name |
|`LngIsoCode` | String | null | Language of the Product name |

**Return:** String with value of `success`

</details>

<hr>

## Delete
<details>
<summary>
Delete - Details
</summary>

 Deletes a Product

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Product_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `PrcCode`| Integer | | Product Code |

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>