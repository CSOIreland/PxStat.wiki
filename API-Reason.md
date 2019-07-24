[Home](Home) / [API](API) / [Reason](API-Reason)

### The API **Reason** APIs to control creating, deleting, updating and reading Reasons. Methods list with Parameters and Return examples.

## Read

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

<hr>

## Create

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

<hr>

## Update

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

<hr>

## Delete

Deletes a Reason

**Authentication:** `Windows`

**Privilege:** `Administrator` , `Power User` 

**Method:** `PxStat.System.Settings.Reason_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RsnCode` | String |  | A Code for the Reason for a Release|

**Return:** String with value of `success`
