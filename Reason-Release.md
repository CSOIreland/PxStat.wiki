[Home](Home) / [API](API) / [Reason Release](Reason-Release)

### The API **Reason Release** These APIs are used to Create, Read, Update and Delete the Reason data for a Release. Methods list with Parameters and  Return examples.

## Read

Reads a ReasonRelease. If a Reason Code `RsnCode` parameter is sent then only the Reason Releases corresponding to that Reason Code `RsnCode `and the Release Code `RlsCode `are returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.ReasonRelease_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`| Int | | Release Code|
| `RsnCode`| String | null|Reason Code |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `RlsCode`| Int| Release Code|
| `RsnCode`| String | Reason Code|
| `RsnValueExternal`| String |Value of External Reason |
| `RsnValueInternal`| String |Value of Internal Reason |
| `CmmValue`| String |Comment Value |

<hr>

## Create

Creates a Reason Release

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Data.ReasonRelease_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`|Int  | |Release Code |
| `RsnCode`|String | |Reason Code |
| `CmmValue`| String | |Comment Value |
| `LngIsoCode`| String |[Default language ISO code for system] |ISO Language Code |

**Return:** String with value of `success`

<hr>

## Update

Updates a Reason Release

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Data.ReasonRelease_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`|Int  | |Release Code |
| `RsnCode`|String | |Reason Code |
| `CmmValue`| String | |Comment Value |
| `LngIsoCode`| String |[Default language ISO code for system] |ISO Language Code |

**Return:** String with value of `success`

<hr>

## Delete

 Deletes a Reason Release

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.ReasonRelease_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`|Int  | |Release Code |
| `RsnCode`|String | |Reason Code |

**Return:** String with value of `success`
