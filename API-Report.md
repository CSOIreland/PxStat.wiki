[Home](Home) / [API](API) / [Report](API-Report)

## Read.

Reads a Quality Report. 

**Authentication:** `Windows` 

**Privilege :** n/a

**Method:** `PxStat.Report.ReleaseAudit_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| DateFrom| Date ('YYYY-MM-DD') |  | Date From|
| DateTo| Date ('YYYY-MM-DD') |  |Date To |
| `GrpCode`| Array[String] | | Group Code|
| `RsnCode`| Array[String] | | Reason Code|
| `LngIsoCode`| String |[Default language ISO code for system] |ISO Language Code |


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `RsnCode`| String| Reason Code|
| `RsnValueExternal`| String| External Reason Value|
| `RsnValueInternal`| String| Internal Reason Value|
| `GrpCode`| String| Group Code|
| `GrpName`| String| Group Name|
| `MtrCode`| String| Matrix Code|
| `MtrTitle`| String| Matrix Title|
| `FrqCode`| String| Frequency Code|
| `FrqValue`| String| Frequency Value|
| `RlsVersion`| String |Release Version|
| `RlsRevision`| String |Release Revison|
| `MtrNote`| String | Matrix Note|
| `RlsExceptionalFlag`| Boolean | Release Exceptional Flag |
| `RlsLiveDatetimeFrom`| Date ('YYYY-MM-DD') |Live Release Date From|
| `RlsLiveDatetimeTo`| Date ('YYYY-MM-DD') |Live Release Date To|

<hr>