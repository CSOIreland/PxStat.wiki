[Home](Home) / [API](API) / [Account](API-Account)

### The API **Account** The Configuration API enables users to force the server to refresh its configuration from the config.server.json and config.global.json files

## Refresh

Refreshes the static configuration after the config files have been modified externally


**Authentication:** `Windows` 

**Privilege :** `Administrator` 

**Method:** `PxStat.Security.Account_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CcnUsername` | String | null | AD User Name|
|`PrvCode` | String | null | AD Privilege Code|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CcnUsername` |string  |AD Account User Name|
|`PrvCode` | string | Code for user privilege |
|`PrvValue` | string | Privilege description |
|`CcnEmail` | string | Email of the account |
|`CcnName` | string | First and last names of user  |

<hr>


