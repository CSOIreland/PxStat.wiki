### The API **Email** APIs to enable the construction and sending of emails as part of the Notification process. 

## GroupMessageCreate

Sends a message to all members of the Groups passed in via the parameters. If no group codes are passed in, then the message will be sent to all Groups.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Notification.Email_API.GroupMessageCreate`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`GroupCodes` | String Array| null or empty| A code to describe the copyright owner of the statistical data |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CprCode`  | String  | A code to describe the Copyright owner of the statistical data  |
|`CprValue` | String  | The name of the Copyright entity  |
|`CprUrl`   | String  | The Url address of the Copyright entity |
|`RlsCount`   | Int| The number of Releases using this Copyright |

<hr>
