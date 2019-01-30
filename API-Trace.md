## Read
Reads trace entries. Type of access constants are defined in the API Constants file. You may get a list of current values by using the ReadType API (see below)
The StartDate and EndDate parameters should use the Sortable Date format, i.e. "yyyy-MM-ddTHH:mm:ss"

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator`

**Method:** `PxStat.Security.Trace_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`StartDate`          | DateTime  |  |Start of Date/Time range for this read.|
|`EndDate`            | DateTime  |  |End of Date/Time range for this read|
|`AuthenticationType` | DateTime  |  |Type of access|

**Return:** `Array` [ `Trace` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`StartDate`          | DateTime  |  | 
|`EndDate`            | DateTime  |  | 
|`AuthenticationType` | DateTime  |  | 

## ReadType
Gets a list of the different Trace criteria. 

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

