[Home](Home) / [API](API) / [Report](API-Report)

## Read.

Reads a Quality Report. 

**Authentication:** `Windows` 

**Privilege :** `Moderator` , `Power User` 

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
| `GrpCode`| String| Group Code|
| `MTR_CODE`| String| Matrix Code|
| `Frequency`| String | Frequency|
| `RLS_CODE`| String |Release code|
| `Release`| String |Release |
| `Footnote`| String |Foot Note |
| `ExceptionalFlag`| Boolean |Exceptional Flag |
| `DateFrom`| Date ('YYYY-MM-DD') |Date From|
| `DateTo`| Date ('YYYY-MM-DD') |Date To|

<hr>