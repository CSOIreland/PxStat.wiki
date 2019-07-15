[Home](Home) / [API](API) / [Reason](API-Reason)

### The API **Reason** APIs to control creating, deleting, updating and reading Reasons. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read - Details
</summary>

Reads a Reason. If no parameters are passed then all Reasons will be returned. If the Reason Code `RsnCode `is passed then only that Reason will be returned. If the Reason Code `RlsCode `is returned then all Reasons for that Release will be returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.System.Settings.Reason_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RsnCode` | String | null | Reason Code|
|`RlsCode` | Int| 0 or empty| Release Code|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`RsnCode`          | String  | A Code for the reason for a release  |
|`RsnValueExternal` | String  | An internal description of the reason for a release |
|`RsnValueInternal` | String  | An external description of the reason for a release  |

</details>

<hr>

## Create
<details>
<summary>
Create - Details
</summary>

Creates a Reason

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.System.Settings.Reason_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RsnCode`          | String | | A Code for the reason for a release  |
|`RsnValueExternal` | String | | An internal description of the reason for a release  |
|`RsnValueInternal` | String | | An internal description of the reason for a release |

**Return:** String with value of `success`

</details>

<hr>

## Update
<details>
<summary>
Update - Details
</summary>

Updates a Reason

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.System.Settings.Reason_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RsnCode`            | String  |  | A Code for the reason for a release   |
|`RsnValueExternal`   | String  |  | An internal description of the reason for a release  |
|`RsnValueInternal`   | String  |  | An internal description of the reason for a release  |

**Return:** String with value of `success`

</details>

<hr>

## Delete
<details>
<summary>
Delete - Details
</summary>

Deletes a Reason

**Authentication:** `Windows`

**Privilege:** `Administrator` , `Power User` 

**Method:** `PxStat.System.Settings.Reason_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RsnCode` | String |  | A Code for the Reason for a Release|

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>
