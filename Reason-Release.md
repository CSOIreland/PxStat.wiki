## Read
<details>
<summary>
Read- Details
</summary>

Reads a ReasonRelease. If a RsnCode parameter is sent then only the ReasonReleases corresponding to that RsnCode and the RlsCode are returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.ReasonRelease_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`| Int | | Release code|
| `RsnCode`| String | null|Reason code |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `RlsCode`| Int| Release code|
| `RsnCode`| String | Reason code|
| `RsnValueExternal`| String |Value of External Reason |
| `RsnValueInternal`| String |Value of Internal Reason |
| `CmmValue`| String |Comment value |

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
| `RlsCode`|Int  | |Release code |
| `RsnCode`|String | |Reason code |
| `CmmValue`| String | |Comment value |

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
| `RlsCode`|Int  | |Release code |
| `RsnCode`|String | |Reason code |
| `CmmValue`| String | |Comment value |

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
| `RlsCode`|Int  | |Release code |
| `RsnCode`|String | |Reason code |

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#read">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>
