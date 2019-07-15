[Home](Home) / [API](API) / [Reason Release](Reason-Release)

### The API **Reason Release** These APIs are used to Create, Read, Update and Delete the Reason data for a Release. Methods list with Parameters and  Return examples.

## Read
<details>
<summary>
Read- Details
</summary>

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

</details>

<hr>

## Create
<details>
<summary>
Create - Details
</summary>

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

**Return:** String with value of `success`

</details>

<hr>

## Update
<details>
<summary>
Update- Details
</summary>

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

**Return:** String with value of `success`

</details>

<hr>

## Delete
<details>
<summary>
Delete- Details
</summary>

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

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>
