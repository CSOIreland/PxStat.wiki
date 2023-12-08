[Home](Home) / [API](API) / [Channel](API-Subscription-Channel)

## Read.

Read all of the available subscription channels. If the ChnCode parameter is supplied then only that channel will be returned, otherwise all channels are returned

**Authentication:** `None` 

**Privilege :** `None` 

**Method:** `PxStat.Subscription.Channel_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `ChnCode` | String|  |Channel Code |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`ChnCode` | String|Channel Code|
|`ChnName`| String|Channel Name|

