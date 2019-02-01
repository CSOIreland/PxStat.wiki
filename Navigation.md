## Read
Reads a summary of Subjects and Products for navigation purposes. If the LngIsoCode parameter is sent then the API will return versions of Product name and Subject name in that language if such translations exist. Otherwise it returns the names in the default Language of the Product/Subject.

**Authentication:** `Windows` 

**Privilege :** `All` 

**Method:** `PxStat.System.Navigation.Navigation_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LngIsoCode`|String |null |ISO Language code |
|`` | | | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`SbjCode`  |Int |Subject code  |
|`SbjValue` |String|Subject name  |
|`product` |Array [Product] | A list of Products associated with this Subject |

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PrcCode`  |Int |Product code  |
|`PrcValue`  |String|Subject code  |
|`PrcReleaseCount`  |Int |Count of live Releases associated with this Product  |


## Search
**Authentication:** `Windows` 

**Privilege :** `All` 

**Method:** `PxStat.System.Navigation.Subject_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`` | | | |
|`` | | | |

**Return:** `Array` [ `` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|``  | |  |
|`` | |  |
|`` | |  |

