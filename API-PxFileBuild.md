## Create
<details>
<summary>
Create - Details
</summary>
Creates a skeleton px file (no time values, no data) based on the supplied parameters

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxFileBuild_API.Create`

**Parameters:**  Array ['JSON'] 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|Array of JSON for each language|


**Example Parameters:**
<details>
<summary>
Example Parameters - Details
</summary>

```json
{
    "MtrCode": "DX13",
    "MtrOfficialFlag": true,
    "LngIsoCode": "en",
    "format": "px",
    "Dimension": [
        {
            "LngIsoCode": "en",
            "MtrTitle": "MatrixTitle",
            "FrqCode": "TLIST(A1)",
            "FrqValue": "MatrixFrequencyValue",
            "MtrNote": "MatrixNote",
            "CprValue": "Central Statistics Office, Ireland",
            "Classification": [
                {
                    "ClsCode": "ClassificationsDX13Code",
                    "ClsValue": "ClassificationsDX13Value",
                    "ClsGeoUrl": "",
                    "Variable": [
                        {
                            "VrbCode": "01",
                            "VrbValue": "State"
                        },
                        {
                            "VrbCode": "02",
                            "VrbValue": "Dublin"
                        },
                        {
                            "VrbCode": "03",
                            "VrbValue": "Cork"
                        }
                    ]
                }
            ],
            "Statistic": [
                {
                    "SttCode": "0001",
                    "SttValue": "Number of persons",
                    "SttUnit": "Number",
                    "SttDecimal": "1"
                },
                {
                    "SttCode": "0002",
                    "SttValue": "Percentage of persons",
                    "SttUnit": "%",
                    "SttDecimal": "6"
                },
                {
                    "SttCode": "0003",
                    "SttValue": "Percentage of area",
                    "SttUnit": "%",
                    "SttDecimal": "4"
                }
            ],
            "StatisticLabel": "MatrixTitle"
        }
    ]
}
```
</details>


**Return:** PX-File
<details>
<summary>
Return: PX-File - Details
</summary>

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
`{"PxFile":"CHARSET="ANSI";`
`AXIS-VERSION="2013";`
`LANGUAGE="en";`
`CREATION-DATE="20190619 15:37";`
`DECIMALS=0;`
`MATRIX="DX13";`
`SUBJECT-AREA="NONE";`
`SUBJECT-CODE="";`
`DESCRIPTION="MatrixTitle (ClassificationsDX13Value)";`
`TITLE="MatrixTitle(ClassificationsDX13Value)";`
`CONTENTS="MatrixTitle";`
`UNITS="Number";`
`UNITS="%";`
`STUB="MatrixTitle","MatrixFrequencyValue";`
`HEADING="ClassificationsDX13Value";`
`CONTVARIABLE="MatrixTitle";`
`VALUES("MatrixTitle")="Number of persons","Percentage of persons","Percentage of area";`
`VALUES("MatrixFrequencyValue")="MatrixFrequencyValue";`
`VALUES("ClassificationsDX13Value")="State","Dublin","Cork";`
`TIMEVAL("MatrixFrequencyValue")=TLIST(A1),"..";`
`CODES("ClassificationsDX13Value")="01","02","03";`
`CODES("MatrixTitle")="0001","0002","0003";`
`DOMAIN("ClassificationsDX13Value")="ClassificationsDX13Code";`
`UNITS("Number of persons")="Number";`
`UNITS("Percentage of persons")="%";`
`UNITS("Percentage of area")="%";`
`REFPERIOD("Number of persons")=" ";`
`REFPERIOD("Percentage of persons")=" ";`
`REFPERIOD("Percentage of area")=" ";`
`BASEPERIOD("Number of persons")=" ";`
`BASEPERIOD("Percentage of persons")=" ";`
`BASEPERIOD("Percentage of area")=" ";`
`SOURCE="Central Statistics Office, Ireland";`
`NOTE="MatrixNote";`
`PRECISION("MatrixTitle","Number of persons")=1;`
`PRECISION("MatrixTitle","Percentage of persons")=6;`
`PRECISION("MatrixTitle","Percentage of area")=4;`
`DATA=`
`".." ".." ".." `
`".." ".." ".." `
`".." ".." "..";`
`","CsvTemplate":""MATRIXTITLE CODE","MATRIXFREQUENCYVALUE(TLIST(A1)) CODE","CLASSIFICATIONSDX13VALUE(CLASSIFICATIONSDX13CODE) CODE"," VALUE""}`
</details>

</details>

<hr>

## Validate Header
<details>
<summary>
Validate Header- Details
</summary>

Validate Header of PX-file

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxFileBuild_API.ValidateHeader`

**Parameters:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`MtrCode`  | String  | |The Matrix Code |
|`MtrOfficialFlag`  | String  || The Matrix Official Flag Code |
|`LngIsoCode`  | String  |`en*` | The LngIsoCode e.g. "en" |
|`format`  | String  |`px*`| The Frequency Code |

*This default may vary depending on API configuration

**Example Parameters:**
<details>
<summary>
Example Parameters - Details
</summary>

```json
{
    "MtrCode": "DX16",
    "MtrOfficialFlag": true,
    "LngIsoCode": "en",
    "format": "px"
}
```
</details>

**Return:** String with value of `success` 

</details>

<hr>

## Validate Dimension
<details>
<summary>
Validate Dimension- Details
</summary>

Validate Dimension for Matrix Properties

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxFileBuild_API.ValidateDimension`

**Parameters:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`MtrTitle`  | String  | |The Title |
|`StatisticLabel`  | String  || The Statistic Label |
|`CprValue`  | String  || The Copyright Value |
|`FrqCode`  | String  || The Frequency Code |
|`FrqValue`  | String  || The Frequency Value |
|`MtrNote`  | String  || The Matrix Note |
|`LngIsoCode`  | String  |`en*`| The LngIsoCode e.g. "en"|

*This default may vary depending on API configuration

**Example Parameters:**
<details>
<summary>
Example Parameters - Details
</summary>

```json
{
    "CprValue": "Central Statistics Office, Ireland",
    "FrqCode": "TLIST(A1)",
    "FrqValue": "MatrixFrequencyValue",
    "LngIsoCode": "en",
    "MtrTitle": "MatrixTitle",
    "MtrNote": "MatrixFrequencyNote",
    "StatisticLabel": "MatrixLabel"
}
```
</details>

**Return:** String with value of `success`

</details>

<hr>

## Validate Statistic
<details>
<summary>
Validate Statistic- Details
</summary>

Validate Statistic for Matrix Properties

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxFileBuild_API.ValidateStatistic`

**Parameters:**  "Statistic" Array [Object] (for each Language)

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SttCode`  | String  | |The Statistic Code|
|`SttValue`  | String  || The Statistic Value |
|`SttUnit`  | String  || The Statistic Unit |
|`SttDecimal`  | String  || The Statistic Decimal|

**Example Parameters:**
<details>
<summary>
Example Parameters - Details
</summary>

```json
{
    "Statistic": [
        {
            "SttCode": "0001",
            "SttValue": "Number of persons",
            "SttUnit": "Number",
            "SttDecimal": "1"
        },
        {
            "SttCode": "0002",
            "SttValue": "Percentage of persons",
            "SttUnit": "%",
            "SttDecimal": "6"
        },
        {
            "SttCode": "0003",
            "SttValue": "Percentage of area",
            "SttUnit": "%",
            "SttDecimal": "4"
        }
    ]
}
```
</details>

**Return:** String with value of `success`

</details>

<hr>

## Validate Classification
<details>
<summary>
Validate Classification- Details
</summary>

Validate Classification for Matrix Properties

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxFileBuild_API.ValidateClassification`

**Parameters:**  [Object] (for each Language)

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`ClsCode`  | String  | |The Classification Code|
|`ClsValue`  | String  || The Classification Value |
|`ClsGeoUrl`  | String  || The Classification Geo Url|
|`Variable`  | Array [Object] || The Classification Variable's list|

`Variable`

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`VrbCode`  | String  | |The Variable Code|
|`VrbValue`  | String  || The Variable Value |


**Example Parameters:**
<details>
<summary>
Example Parameters - Details
</summary>

```json
{
    "ClsCode": "ClassificationsCode",
    "ClsValue": "ClassificationsValue",
    "ClsGeoUrl": "",
    "Variable": [
        {
            "VrbCode": "01",
            "VrbValue": "State"
        },
        {
            "VrbCode": "02",
            "VrbValue": "Dublin"
        },
        {
            "VrbCode": "03",
            "VrbValue": "Cork"
        }
    ]
}
```
</details>

**Return:** String with value of `success`

</details>

<hr>

## Get Data Template CSV file
<details>
<summary>
Get Data Template CSV file - Details
</summary>

Get Data Template CSV file for PX-File. Data template specific to PX-File Metadata required to attach/update statistic data to PX-File.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxFileBuild_API.getDataTemplate`

**Parameters:**   PX-File encoded "Base64" format (DX13.20190619T150628.px)

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`MtrInput`  | JSON [object] || encoded "Base64" format |


**Example Parameters:**
<details>
<summary>
Example Parameters - Details
</summary>

```json
{
    "MtrInput": "data:text/x-pcaxis;base64,Q0hBUlNFVD0iQU5TSSI7DQpBWElTLVZFUlNJT049IjIwMTMiOw0KTEFOR1VBR0U9ImVuIjsNCkNSRUFUSU9OLURBVEU9IjIwMTkwNjE5IDE1OjM3IjsNCkRFQ0lNQUxTPTA7DQpNQVRSSVg9IkRYMTMiOw0KU1VCSkVDVC1BUkVBPSJOT05FIjsNClNVQkpFQ1QtQ09ERT0iIjsNCkRFU0NSSVBUSU9OPSJNYXRyaXhUaXRsZSAoQ2xhc3NpZmljYXRpb25zRFgxM1ZhbHVlKSI7DQpUSVRMRT0iTWF0cml4VGl0bGUoQ2xhc3NpZmljYXRpb25zRFgxM1ZhbHVlKSI7DQpDT05URU5UUz0iTWF0cml4VGl0bGUiOw0KVU5JVFM9Ik51bWJlciI7DQpVTklUUz0iJSI7DQpTVFVCPSJNYXRyaXhUaXRsZSIsIk1hdHJpeEZyZXF1ZW5jeVZhbHVlIjsNCkhFQURJTkc9IkNsYXNzaWZpY2F0aW9uc0RYMTNWYWx1ZSI7DQpDT05UVkFSSUFCTEU9Ik1hdHJpeFRpdGxlIjsNClZBTFVFUygiTWF0cml4VGl0bGUiKT0iTnVtYmVyIG9mIHBlcnNvbnMiLCJQZXJjZW50YWdlIG9mIHBlcnNvbnMiLCJQZXJjZW50YWdlIG9mIGFyZWEiOw0KVkFMVUVTKCJNYXRyaXhGcmVxdWVuY3lWYWx1ZSIpPSJNYXRyaXhGcmVxdWVuY3lWYWx1ZSI7DQpWQUxVRVMoIkNsYXNzaWZpY2F0aW9uc0RYMTNWYWx1ZSIpPSJTdGF0ZSIsIkR1YmxpbiIsIkNvcmsiOw0KVElNRVZBTCgiTWF0cml4RnJlcXVlbmN5VmFsdWUiKT1UTElTVChBMSksIi4uIjsNCkNPREVTKCJDbGFzc2lmaWNhdGlvbnNEWDEzVmFsdWUiKT0iMDEiLCIwMiIsIjAzIjsNCkNPREVTKCJNYXRyaXhUaXRsZSIpPSIwMDAxIiwiMDAwMiIsIjAwMDMiOw0KRE9NQUlOKCJDbGFzc2lmaWNhdGlvbnNEWDEzVmFsdWUiKT0iQ2xhc3NpZmljYXRpb25zRFgxM0NvZGUiOw0KVU5JVFMoIk51bWJlciBvZiBwZXJzb25zIik9Ik51bWJlciI7DQpVTklUUygiUGVyY2VudGFnZSBvZiBwZXJzb25zIik9IiUiOw0KVU5JVFMoIlBlcmNlbnRhZ2Ugb2YgYXJlYSIpPSIlIjsNClJFRlBFUklPRCgiTnVtYmVyIG9mIHBlcnNvbnMiKT0iICI7DQpSRUZQRVJJT0QoIlBlcmNlbnRhZ2Ugb2YgcGVyc29ucyIpPSIgIjsNClJFRlBFUklPRCgiUGVyY2VudGFnZSBvZiBhcmVhIik9IiAiOw0KQkFTRVBFUklPRCgiTnVtYmVyIG9mIHBlcnNvbnMiKT0iICI7DQpCQVNFUEVSSU9EKCJQZXJjZW50YWdlIG9mIHBlcnNvbnMiKT0iICI7DQpCQVNFUEVSSU9EKCJQZXJjZW50YWdlIG9mIGFyZWEiKT0iICI7DQpTT1VSQ0U9IkNlbnRyYWwgU3RhdGlzdGljcyBPZmZpY2UsIElyZWxhbmQiOw0KTk9URT0iTWF0cml4Tm90ZSI7DQpQUkVDSVNJT04oIk1hdHJpeFRpdGxlIiwiTnVtYmVyIG9mIHBlcnNvbnMiKT0xOw0KUFJFQ0lTSU9OKCJNYXRyaXhUaXRsZSIsIlBlcmNlbnRhZ2Ugb2YgcGVyc29ucyIpPTY7DQpQUkVDSVNJT04oIk1hdHJpeFRpdGxlIiwiUGVyY2VudGFnZSBvZiBhcmVhIik9NDsNCkRBVEE9DQoiLi4iICIuLiIgIi4uIiANCiIuLiIgIi4uIiAiLi4iIA0KIi4uIiAiLi4iICIuLiI7DQo="
}
```
</details>

**Return:** CSV file (comma-separated)

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|CSV file (comma-separated) - number of columns depends and values of PX-File Metadata|

**Example Return:** Excel view

|          A         |           B        |           C        |           D        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `MATRIXTITLE CODE` | `MATRIXFREQUENCYVALUE(TLIST(A1)) CODE` |  `CLASSIFICATIONSDX13VALUE(CLASSIFICATIONSDX13CODE) CODE` | `VALUE` |

**Example Return:** CSV file content

`"MATRIXTITLE CODE","MATRIXFREQUENCYVALUE(TLIST(A1)) CODE","CLASSIFICATIONSDX13VALUE(CLASSIFICATIONSDX13CODE) CODE"," VALUE"`
</details>

<hr>

XXXXXXXXXXXXXXXXXXXXXX

## Update Metadata
<details>
<summary>
Update Metadata - Details
</summary>

Update Metadata for specific PX-file and associated Data CSV file.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxFileBuild_API.UpdateMetadata`

**Parameters:**  [Object] (for each Language)

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`MtrCode`  | String  | |The Matrix Code|
|`MtrOfficialFlag`  | String  || The Matrix Official Flag |
|`LngIsoCode`  | String  |`en*`| LngIsoCode e.g. "en"|
|`MtrInput`  | Array [Object] || The Classification Variable's list|
|`format`  | Array [Object] || The Classification Variable's list|
|`Dimension`  | Array [Object] || The Dimension list for each language|

*This default may vary depending on API configuration

`Variable`

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`VrbCode`  | String  | |The Variable Code|
|`VrbValue`  | String  || The Variable Value |


**Example Parameters:**
<details>
<summary>
Example Parameters - Details
</summary>

```json
{
    "ClsCode": "ClassificationsCode",
    "ClsValue": "ClassificationsValue",
    "ClsGeoUrl": "",
    "Variable": [
        {
            "VrbCode": "01",
            "VrbValue": "State"
        },
        {
            "VrbCode": "02",
            "VrbValue": "Dublin"
        },
        {
            "VrbCode": "03",
            "VrbValue": "Cork"
        }
    ]
}
```
</details>

**Return:** String with value of `success`

</details>


<p align="right">
<a href="#Create">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>
