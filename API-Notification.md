[Home](Home) / [API](API) / [Query](API-Notification)

## Send.

Send an email notification.

**Authentication:** `Windows`, `Firebase` 

**Privilege :**  `Administrator` , `Power User`

**Method:** `PxStat.Subscription.NotificationChannel_API.Send`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LgnIsoCode` | String  | System Default Language ||
|`ChnCode`    | String|  | Channel code|
|`EmailBody`    | String|  | Body of the email|
|`EmailSubject`    | String|  | Subject of the email |
|`SingleLanguage`    | Bool|  | Flag for single language|

**Return:** String with value of `success`

