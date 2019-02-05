## Read
Reads a ReasonRelease. If a RsnCode parameter is sent then only the ReasonReleases corresponding to that RsnCode and the RlsCode are returned.

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser` `Moderator`

**Method:** `PxStat.Data.ReasonRelease_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`| Int | | Release code|
| `RsnCode`| String | null|Reason code |

**Return:** `Array` [ `ReasonRelease` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `RlsCode`| Int| Release code|
| `RsnCode`| String | Reason code|
| `RsnValueExternal`| String |Value of External Reason |
| `RsnValueInternal`| String |Value of Internal Reason |
| `CmmValue`| String |Comment value |
