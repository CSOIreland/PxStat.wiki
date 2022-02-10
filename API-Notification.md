[Home](Home) / [API](API) / [Query](API-Notification)

## Send.

Send an email notification.

**Authentication:** `Windows`, `Firebase` 

**Privilege :**  `Administrator` , `Moderator` , `Power User`

**Method:** `PxStat.Subscription.NotificationChannel_API.Send`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LgnIsoCode` | String  |   | ISO Language code|
|`ChnCode`    | String|  | Firebase access token*|
|`EmailBody`    | String|  | Tag name for widget query|
|`EmailSubject`    | String|  | Matrix name |
|`SingleLanguage`    | Bool|  | Snippet object Note: Query field is the widget query in Base64|

**Return:** String with value of `success`

