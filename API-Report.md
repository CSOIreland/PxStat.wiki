[Home](Home) / [API](API) / [Report](API-Report)

## Read.

Reads a Quality Report. 

**Authentication:** `Windows` 

**Privilege :** `Moderator` , `Power User` 

**Method:** `PxStat.Data.ReleaseProductAssociation_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`| Int | | Release Code|
| `LngIsoCode`| String |[Default language ISO code for system] |ISO Language Code |


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `PrcCode`| Int| Product Code|
| `ProductValue`| String | Product value|
| `SbjCode`| String |Subject code|
| `SbjValue`| String |Subject value |

<hr>