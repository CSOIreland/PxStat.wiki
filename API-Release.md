## Read
Reads a Release. The view is restricted based on User Group membership.

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator`

**Method:** `Pxstat.Data.Release_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release code |

**Return:** `Array` [ `Release` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`MtrCode` |String  | Code of the Matrix associated with this Release |
|`RlsCode` | Int  | Release code |
|`RlsVersion` | Int | Release Version |
|`RlsRevision` | Int  |Release Revision |
|`RlsLiveFlag` | Boolean | Indicates this is a Live Release |
|`RlsLiveDatetimeFrom` | Datetime |  Start of Release period|
|`RlsLiveDatetimeTo` |Datetime | End of Release period  |
|`RlsDependencyFlag` |Boolean|Flag to indicate a Dependency |
|`RlsEmergencyFlag` |Boolean | Flag to indicate an Emergency Release |
|`RlsReservationFlag` |Boolean |Flag to indicate Reservation |
|`RlsArchiveFlag` | Boolean |Flag to indicate Archive |
|`RlsAnalyticalFlag` | Boolean |Flag to indicate Analytical |
|`RlsAlertFlag` | Boolean |Flag to indicate an Alert  |
|`GrpCode` | String | Group code of Group to which this Release is assigned|
|`GrpName` | String | Group name of Group to which this Release is assigned |
|`CmmCode` | Int| Code to identify the Comment associated with this Release |
|`CmmValue` | String | The Comment associated with this Release |
|`SbjCode` | String |Code to identify the Subject of this Release |
|`SbjValue` |String  |Name of the Subject of this Release  |
|`PrcCode` |String |Code to identify the Product of this Release |
|`PrcValue` | String  |Name of the Product of this Release |

## ReadList
 Returns the list of releases for a given matrix code. The view is restricted based on User Group membership.

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator`

**Method:** `Pxstat.Data.Release_API.ReadList`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`MtrCode` | String |  | Code of the Matrix associated with this Release|

**Return:** `Array` [ `Release` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`MtrCode` |String  | Code of the Matrix associated with this Release |
|`RlsCode` | Int  | Release code |
|`RlsAlertFlag` | Boolean |Flag to indicate an Alert  |
|`RlsAnalyticalFlag` | Boolean |Flag to indicate Analytical |
|`RlsArchiveFlag` | Boolean |Flag to indicate Archive |
|`RlsLiveFlag` | Boolean | Indicates this is a Live Release |
|`RlsLiveDatetimeTo` |Datetime | End of Release period  |
|`RlsReservationFlag` |Boolean |Flag to indicate Reservation |
|`RlsRevision` | Int  |Release Revision |
|`RlsVersion` | Int | Release Version |
|`RlsDependencyFlag` |Boolean|Flag to indicate a Dependency |
|`RlsEmergencyFlag` |Boolean | Flag to indicate an Emergency Release |
|`RlsLiveDatetimeFrom` | Datetime |  Start of Release period|


## ReadListByProduct
Reads a list of Releases that are associated with a given Product

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser` 

**Method:** `Pxstat.Data.Release_API.Read.ReadListByProduct`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`PrcCode`| Int |  | Code to identify the Product  |



**Return:** `Array` [ `Release` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`MtrCode`|String  |Code of the Matrix associated with this Release |
|`RlsCode`|Int  | Release code|
|`RlsRevision`|Int  |Release Revision |
|`RlsVersion`|Int |Release Version  |


## DeleteWip
 Deletes a Release - only if it is Work in Progress (WIP)

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser`

**Method:** `Pxstat.Data.Release_API.Read.DeleteWip`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`|Int  | |Release code |

**Return:** `success` or  `error`


## UpdateAnalyticalFlag
Updates the value of the Release Analytical flag

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser`

**Method:** `Pxstat.Data.Release_API.Read.UpdateAnalyticalFlag`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`| Int | |Release code |
| `RlsAnalyticalFlag`| Boolean | |Flag to indicate Analytical |

**Return:** `success` or  `error`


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



