## Read
Entry point to the API method - Reads trace entries

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator`

**Method:** `PxStat.Security.Trace_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`StartDate`          | DateTime  |  | |
|`EndDate`            | DateTime  |  | |
|`AuthenticationType` | DateTime  |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`StartDate`          | DateTime  |  | 
|`EndDate`            | DateTime  |  | 
|`AuthenticationType` | DateTime  |  | 

## ReadType
Entry point to the API method - Gets a list of the different Trace criteria. No parameters are passed hence no validation takes place

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator`

**Method:** `PxStat.Security.Trace_API.ReadType`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|``  |   |  | |


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |   |  |
|`` |   |  |

