## Read
Returns the Matrix for a given release code and language

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator`

**Method:** `PxStat.Data.Matrix_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LngIsoCode` | String  |  | |
|`RlsCode`    | Integer |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`MtrCode`|String | Matrix Identifier |
|`MtrTitle`     | String| Matrix Title |
|`MtrNote`     | |  |
|`MtrOfficialFlag`     | |  |
|`MtrInput`     | |  |
|`CcnUsernameCreate`     | |  |
|`DtgCreateDatetime`     | |  |
|`CcnUsernameUpdate`     | |  |
|`DtgUpdateDatetime`     | |  |
|`RlsCode`     | |  |
|`RlsVersion`     | |  |
|`RlsRevision`     | |  |
|`RlsLiveFlag`     | |  |
|`RlsLiveDatetimeFrom`     | |  |
|`RlsLiveDatetimeTo`     | |  |
|`RlsDependencyFlag`     | |  |
|`RlsEmergencyFlag`     | |  |
|`RlsReservationFlag`     | |  |
|`RlsArchiveFlag`     | |  |
|`RlsAnalyticalFlag`     | |  |
|`RlsAlertFlag`     | |  |
|`LngIsoCode`     | |  |
|`LngIsoName`     | |  |
|`CprValue`     | |  |
|`CprCode`     | |  |
|`FrqValue`     | |  |
|`FrqCode`     | |  |
|`FrmType`     | |  |
|`FrmVersion`     | |  |
|`GrpCode`     | |  |
|`GrpName`     | |  |
|`GrpContactName`     | |  |
|`GrpContactPhone`     | |  |
|`GrpContactEmail`     | |  |
|`CmmCode`     | |  |
|`CmmValue`     | |  |
|`SbjCode`     | |  |
|`SbjValue`     | |  |
|`PrcCode`     | |  |
|`PrcValue`     | |  |


## ReadCodeList
Returns the list of matrices base on the user profile

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator`

**Method:** `PxStat.Data.Matrix_API.ReadCodeList`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`` |  |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |   | |




## Create
 

**Authentication:** `` 

**Privilege :** `` 

**Method:** ``

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| |  |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |  |  |
|`` |  |  |
|`` |  |  |


## Update


**Authentication:** `` 

**Privilege :** `` 

**Method:** ``

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|``|  |  |  |
|`` |  |  |  |
|`` |  |  |  |
|`` |  |  |  |
|`` |  |  |  |


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|``|   | |

## Delete
 Entry point to the API method - Deletes a Copyright

**Authentication:** `` 

**Privilege :** `` 

**Method:** ``

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| ``|  | | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| ``| String | |
| ``| String | |


