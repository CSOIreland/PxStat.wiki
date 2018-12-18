## Read
Entry point to the API method - Reads a Reason. Return the list of entities that have been found.

**Authentication:** `Anonymous` 

**Privilege :** `PowerUser/Moderator.` 

**Method:** `PxStat.System.Settings.Reason.Reason_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RsnCode` | String | null | optional varchar(32)|
  RlsCode?

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`RsnCode`          | String | varchar(32) |
|`RsnValueExternal` | String  | varchar(256) |
|`RsnValueInternal` | String  | varchar(256) |

## Create
Entry point to the API method -  Creates a Reason
 

**Authentication:** `Anonymous` 

**Privilege :** `PowerUser/Moderator` 

**Method:** `PxStat.System.Settings.Reason.Reason_API..Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RsnCode`          | String | None | varchar(32) |
|`RsnValueExternal` | String | None | varchar(256) |
|`RsnValueInternal` | String | None | varchar(256)|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`RsnCode`            | String | varchar(32)  |
|`RsnValueInternal`   | String | varchar(256) |
|`RsnValueExternal`   | String | varchar(256) |



## Update
Entry point to the API method - Updates an existing copyright


**Authentication:** `Anonymous` 

**Privilege :** `PowerUser/Moderator` 

**Method:** `PxStat.System.Settings.Reason.Reason_API..Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RsnCode`    | String  | None  |  varchar(32)  |
|`RsnValueExternal` | String  | None | varchar(32) |
|`RsnValueInternal`   | String  | None | varchar(256) |




**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`RsnCode` | String  | varchar(32)  |
|`RsnValueInternal`   | String  | varchar(256) |
|`RsnValueExternal`     | String  | varchar(256) |

## Delete
 Entry point to the API method - Deletes a Reason

**Authentication:** `Anonymous` 

**Privilege :** `PowerUser/Moderator` 

**Method:** `PxStat.System.Settings.Reason.Reason_API..Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RsnCode` | String  | varchar(32)  |
|`RsnValueInternal`   | String  | varchar(256) |
|`RsnValueExternal`     | String  | varchar(256) |

**Return:** Message.




