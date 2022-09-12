[Home](Home) / [API](API) / [Release Product](Release-Product)

## Read.

Reads a Release Product association. 

**Authentication:** `Windows` 

**Privilege :** `Moderator` , `Power User` 

**Method:** `PxStat.Data.ReleaseProductAssociation_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`| Int | | Release Code|
| `LngIsoCode`| String |[Default language ISO code for system] |ISO Language Code |
<hr>

## Create.

Creates a Release Product association.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Data.ReasonRelease_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`|Int  | |Release Code |
| `RsnCode`|String | |Reason Code |
| `CmmValue`| String | null|Comment Value |
| `LngIsoCode`| String |[Default language ISO code for system] |ISO Language Code |

**Return:** String with value of `success`

<hr>

## Update.

Updates a Reason Release Comment.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Data.ReasonRelease_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`|Int  | |Release Code |
| `RsnCode`|String | |Reason Code |
| `CmmValue`| String ||Comment Value |

**Return:** String with value of `success`

<hr>

## Delete.

 Deletes a Reason Release.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.ReasonRelease_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`|Int  | |Release Code |
| `RsnCode`|String | |Reason Code |

**Return:** String with value of `success`
