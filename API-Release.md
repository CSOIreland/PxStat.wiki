[Home](Home) / [API](API) / [Release](API-Release)

### The API **Release** These APIs are concerned with reading and amending Releases. Methods list with Parameters and  Return examples.


## Read
<details>
<summary>
Read- Details
</summary>

Reads a Release. The view is restricted based on User Group membership.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `Pxstat.Data.Release_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release Code |
|language|String|`en*`|LngIsoCode e.g. "en"|
|CcnUsername |String  | System User  |System User |

*This default may vary depending on API configuration

**Return:**  `Object`
<details>
<summary>
`Object` - Details
</summary>

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`MtrCode` |String  | Code of the Matrix associated with this Release |
|`RlsCode` | Int  | Release Code |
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
|`GrpCode` | String | Code of Group to which this Release is assigned|
|`GrpName` | String |Name of Group to which this Release is assigned |
|`CmmCode` | Int| Code to identify the Comment associated with this Release |
|`CmmValue` | String | The Comment associated with this Release |
|`SbjCode` | String |Code to identify the Subject of this Release |
|`SbjValue` |String  |Name of the Subject of this Release  |
|`PrcCode` |String |Code to identify the Product of this Release |
|`PrcValue` | String  |Name of the Product of this Release |

</details>

</details>

<hr>


## Read List
<details>
<summary>
Read List- Details
</summary>

 Returns the list of releases for a given Matrix Code. The view is restricted based on User Group membership.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `Pxstat.Data.Release_API.ReadList`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`MtrCode` | String |  | Code of the Matrix associated with this Release|

**Return:** `Array` [ `Object` ]
<details>
<summary>
`Object` - Details
</summary>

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

</details>

</details>

<hr>

## Read List By Product
<details>
<summary>
Read List By Product- Details
</summary>

Reads a list of Releases that are associated with a given Product

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`

**Method:** `Pxstat.Data.Release_API.ReadListByProduct`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`PrcCode`| Int |  | Code to identify the Product  |



**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`MtrCode`|String  |Code of the Matrix associated with this Release |
|`RlsCode`|Int  | Release Code|
|`RlsRevision`|Int  |Release Revision |
|`RlsVersion`|Int |Release Version  |

</details>

<hr>

## Update Analytical Flag
<details>
<summary>
Update Analytical Flag- Details
</summary>

Updates the value of the Release Analytical flag

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`

**Method:** `Pxstat.Data.Release_API.UpdateAnalyticalFlag`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`| Int | |Release Code |
| `RlsAnalyticalFlag`| Boolean | |Flag to indicate Analytical |

**Return:** String with value of `success`

</details>

<hr>

## Update Dependency Flag
<details>
<summary>
Update Dependency Flag- Details
</summary>

Updates the value of the Dependency Flag

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`

**Method:** `Pxstat.Data.Release_API.UpdateDependencyFlag`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`|Int  | |Release Code |
| `RlsDependencyFlag`|Boolean  | |RlsDependencyFlag |

**Return:** String with value of `success`

</details>

<hr>

## Update Product
<details>
<summary>
Update Product- Details
</summary>

Updates the Product associated with the Release

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`

**Method:** `Pxstat.Data.Release_API.UpdateProduct`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`| Int | | Release Code|
| `PrcCode`|Int  | |Product Code |

**Return:** String with value of `success`

</details>

<hr>

## Update Comment
<details>
<summary>
Update Comment- Details
</summary>

Updates the Comment of a Release

**Authentication:** `Windows` 

**Privilege :**`Administrator` , `Power User` 

**Method:** `Pxstat.Data.Release_API.UpdateComment`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`|Int  | |Release Code |
| `CmmValue`|String  | |Comment string |

**Return:** String with value of `success`

</details>

<hr>

## Delete Comment
<details>
<summary>
Delete Comment - Details
</summary>

Deletes a Release Comment

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`

**Method:** `Pxstat.Data.Release_API.DeleteComment`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `RlsCode`| Int | |Release Code |

**Return:** String with value of `success`
</details>

<hr>

<p align="right">
<a href="#read">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>