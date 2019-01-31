## Read
Reads Products. If neither SbjCode nor PrcCode are supplied then all Products will be returned. If either or both of these parameters are supplied then the products corresponding to these codes will be returned.<p>
If LngIsoCode is supplied then the API will return a translation of the product and subject names if they exist. If there is no translation available then the API will return product and subject names in the default language of that Product.

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser` 

**Method:** `PxStat.System.Navigation.Product_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjCode`| Integer | 0 or empty |Subject code |
|`PrcCode`| Integer | 0 or empty |Product code |
|`LngIsoCode`| String| null |ISO Language code |

**Return:** `Array` [ `Product` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PrcCode` | Integer  | Product code | 
|`PrcValue` | Integer  | Product name | 
|`SbjCode` | Integer  | Subject code | 
|`SbjValue` | Integer  | Subject name | 
|`PrcReleaseCount` | Integer  | Count of live Releases featuring this Product | 

## Create
Inserts a new record into the TD_Product table 

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser` 

**Method:** `PxStat.System.Navigation.Product_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`PrcValue`  | String |  | Product name |
|`SbjCode`   | Integer |  | Subject code of the Product|
|`LngIsoCode`   | String|  | Default Language ISO of the Product|

**Return:** `success` or `error`



## Update
Updates a Product. If LngIsoCode is supplied and if this Language is different from the current Product Language then it is assumed that we are adding or updating a translation of the Product name to the alternative Language. If LngIsoCode is not supplied then any update of Product name will be in the Product's default Language.


**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser` 

**Method:** `PxStat.System.Navigation.Product_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`PrcCode`  | Integer |  | Product code |
|`SbjCode`  | Integer |  | Subject code |
|`PrcValue` | String |  | Product name |
|`LngIsoCode` | String | null | Language of the Product name |

**Return:** `success` or `error`

## Delete
 Deletes a Product

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser` 

**Method:** `PxStat.System.Navigation.Product_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `PrcCode`| Integer | | Product Code |

**Privilege :** `Admin` `PowerUser`

