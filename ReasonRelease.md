## Read
Reads a ReasonRelease. If a RsnCode parameter is sent then only the ReasonReleases corresponding to that RsnCode and the RlsCode are returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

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

## Create
Creates a ReasonRelease

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Data.ReasonRelease_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`|Int  | |Release code |
| `RsnCode`|String | |Reason code |
| `CmmValue`| String | |Comment value |

**Return:** String with value of `success` or error


## Update
Updates a ReasonRelease

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Data.ReasonRelease_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`|Int  | |Release code |
| `RsnCode`|String | |Reason code |
| `CmmValue`| String | |Comment value |

**Return:** String with value of `success` or error

## Delete
 Deletes a ReasonRelease

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.ReasonRelease_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`|Int  | |Release code |
| `RsnCode`|String | |Reason code |

**Return:** String with value of `success` or error

