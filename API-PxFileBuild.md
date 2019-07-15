[Home](Home) / [API](API) / [Px File Build](API-PxFileBuild)

### The API **Px File Build** PxFileBuild is a set of APIs for creating new data. Methods list with Parameters and Return examples.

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

## Validate Period
<details>
<summary>
Validate Period- Details
</summary>

Validate Period for Matrix Properties

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxFileBuild_API.ValidatePeriod`

**Parameters:**  List of Period's

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`Period`  | Array [`Object`] || The Period list|

`Period`

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|PrdCode| String| | Period Code |
|PrdValue| String| |  Period Value|

**Example Parameters:**
<details>
<summary>
Example Parameters - Details
</summary>

```json
{
     "Period": [
                    {
                        "PrdCode": "2013Q3",
                        "PrdValue": "2013Q3"
                    },
                    {
                        "PrdCode": "2013Q3x",
                        "PrdValue": "2013Q3x"
                    }
                ]
}
```
</details>

**Return:** String with value of `success`

</details>

<hr>

## Read Json Stat 
<details>
<summary>
Read Json Stat  - Details
</summary>

Return Json Stat object from specivic PX-file

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxFileBuild_API.ReadJsonStat`

**Parameters:**  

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
        "MtrInput": "data:application/octet-stream;base64,Q0hBUlNFVD0iQU5TSSI7DQpBWElTLVZFUlNJT049IjIwMTMiOw0KTEFOR1VBR0U9ImVuIjsNCkxBTkdVQUdFUz0iZW4iLCJnYSI7DQpDUkVBVElPTi1EQVRFPSIiOw0KREVDSU1BTFM9MDsNCk1BVFJJWD0iQUNPREUiOw0KU1VCSkVDVC1BUkVBPSJOT05FIjsNClNVQkpFQ1QtQ09ERT0iIjsNCkRFU0NSSVBUSU9OPSJUaGUgdGl0bGUiOw0KVElUTEU9IlRoZSB0aXRsZShTZXgsQ291bnR5KSI7DQpDT05URU5UUz0iVGhlIHRpdGxlIjsNClVOSVRTPSJQZW9wbGUiOw0KVU5JVFM9IlBlcmNlbnRhZ2UiOw0KU1RVQj0iSXRlbSIsIlllYXJseSI7DQpIRUFESU5HPSJTZXgiLCJDb3VudHkiOw0KQ09OVFZBUklBQkxFPSJJdGVtIjsNClZBTFVFUygiSXRlbSIpPSJVbmVtcGxveWVkIHBlcnNvbnMgMTUgeWVhcnMgYW5kIG9sZGVyIiwiVW5lbXBsb3ltZW50IFJhdGUiOw0KVkFMVUVTKCJZZWFybHkiKT0iWWVhcmx5IjsNClZBTFVFUygiU2V4Iik9Ik1hbGUiLCJGZW1hbGUiOw0KVkFMVUVTKCJDb3VudHkiKT0iQ29yayIsIkxpbWVyaWNrIiwiV2F0ZXJmb3JkIjsNClRJTUVWQUwoIlllYXJseSIpPVRMSVNUKEExKSwiLi4iOw0KQ09ERVMoIlNleCIpPSJNIiwiRiI7DQpDT0RFUygiQ291bnR5Iik9IkNLIiwiTEsiLCJXVCI7DQpDT0RFUygiSXRlbSIpPSJRTEYwOEMwMSIsIlFMRjA4QzAyIjsNCkRPTUFJTigiU2V4Iik9IjAxIjsNCkRPTUFJTigiQ291bnR5Iik9IjAyIjsNCk1BUCgiQ291bnR5Iik9IkFCQ0QiOw0KVU5JVFMoIlVuZW1wbG95ZWQgcGVyc29ucyAxNSB5ZWFycyBhbmQgb2xkZXIiKT0iUGVvcGxlIjsNClVOSVRTKCJVbmVtcGxveW1lbnQgUmF0ZSIpPSJQZXJjZW50YWdlIjsNClJFRlBFUklPRCgiVW5lbXBsb3llZCBwZXJzb25zIDE1IHllYXJzIGFuZCBvbGRlciIpPSIgIjsNClJFRlBFUklPRCgiVW5lbXBsb3ltZW50IFJhdGUiKT0iICI7DQpCQVNFUEVSSU9EKCJVbmVtcGxveWVkIHBlcnNvbnMgMTUgeWVhcnMgYW5kIG9sZGVyIik9IiAiOw0KQkFTRVBFUklPRCgiVW5lbXBsb3ltZW50IFJhdGUiKT0iICI7DQpTT1VSQ0U9IkNlbnRyYWwgU3RhdGlzdGljcyBPZmZpY2UsIElyZWxhbmQiOw0KTk9URT0iQSBub3RlIC0gU3ViamVjdHMgYXJlIG1hbmFnZWQgdmlhIFB4U3RhdC5TeXN0ZW0uTmF2aWdhdGlvbi5TdWJqZWN0X0FQSS4gU2ltaWxhcmx5IHRvIFByb2R1Y3RzLCBTdWJqZWN0cyBhcmUgaW5pdGlhbGx5IGRlZmluZWQgaW4gdGhlIGRlZmF1bHQgbGFuZ3VhZ2UgYnV0IGFsdGVybmF0aXZlIGxhbmd1YWdlIHZlcnNpb25zIGNhbiBiZSBjcmVhdGVkIHZpYSB0aGUgVXBkYXRlIG1ldGhvZC4gT25jZSB0aGUgYWx0ZXJuYXRpdmVzIGFyZSBjcmVhdGVkLCBpdCBpcyBwb3NzaWJsZSB0byBzcGVjaWZ5IHdoaWNoIGxhbmd1YWdlIHZlcnNpb24gd2Ugd2FudCBpbiB0aGUgUmVhZCBhY3Rpb24uIElmIGEgdmVyc2lvbiBleGlzdHMgaW4gdGhlIHJlcXVlc3RlZCBsYW5ndWFnZSwgdGhpcyB3aWxsIGJlIHJldHVybmVkLCBpZiBpdCBkb2Vzbid0IGV4aXN0IHRoZW4gdGhlIGRlZmF1bHQgbGFuZ3VhZ2UgdmVyc2lvbiB3aWxsIGJlIHJldHVybmVkLiBUaGUgUHhTdGF0LlN5c3RlbS5OYXZpZ2F0aW9uLk5hdmlnYXRpb25fQVBJLlNlYXJjaCBtZXRob2QgZW5hYmxlcyB0aGUgdXNlciB0byBzZWFyY2ggZm9yIFJlbGVhc2VzIHVzaW5nIGEgY29tYmluYXRpb24gb2YgS2V5d29yZCBzZWFyY2ggYW5kIHNwZWNpZmljIGVudGl0aWVzIHJlbGF0ZWQgdG8gUmVsZWFzZXMuIEZvciBLZXl3b3JkIHNlYXJjaCB0byB3b3JrLCBvbmNlIGVpdGhlciBhIFJlbGVhc2UsIGEgU3ViamVjdCBvciBhIFByb2R1Y3QgYXJlIGNyZWF0ZWQvYW1lbmRlZCB3ZSBjcmVhdGUgYSBzZXQgb2Yga2V5d29yZHMgaW4gb3JkZXIgdG8gZW5hYmxlIGZhc3Qgc2VhcmNoIGFuZCBtYXRjaGluZy4iOw0KUFJFQ0lTSU9OKCJJdGVtIiwiVW5lbXBsb3ltZW50IFJhdGUiKT0xOw0KU1VCSkVDVC1BUkVBW2dhXT0iTk9ORSI7DQpTVUJKRUNULUNPREVbZ2FdPSIiOw0KREVTQ1JJUFRJT05bZ2FdPSJBbiB0ZWlkZWFsIjsNClRJVExFW2dhXT0iQW4gdGVpZGVhbChHbsOpYXMsQ29udGFlKSI7DQpDT05URU5UU1tnYV09IkFuIHRlaWRlYWwiOw0KVU5JVFNbZ2FdPSJEYW9pbmUiOw0KVU5JVFNbZ2FdPSJDw6lhdGFkw6FuIjsNClNUVUJbZ2FdPSLDgWJoYXIiLCJCbGlhbnTDumlsIjsNCkhFQURJTkdbZ2FdPSJHbsOpYXMiLCJDb250YWUiOw0KQ09OVFZBUklBQkxFW2dhXT0iw4FiaGFyIjsNClZBTFVFU1tnYV0oIsOBYmhhciIpPSJEYW9pbmUgRMOtZmhvc3RhaXRoZSAxNSBibGlhbmEgZOKAmWFvaXMgYWd1cyBuw61vcyBzaW5lIiwiUsOhdGEgZMOtZmhvc3Rhw61vY2h0YSI7DQpWQUxVRVNbZ2FdKCJCbGlhbnTDumlsIik9IkJsaWFudMO6aWwiOw0KVkFMVUVTW2dhXSgiR27DqWFzIik9IkZpcmVhbm4iLCJCYWlubmVhbm4iOw0KVkFMVUVTW2dhXSgiQ29udGFlIik9IkNvcmNhaWdoIiwiTHVpbW5lYWNoIiwiUG9ydCBMYWlyZ2UiOw0KVElNRVZBTFtnYV0oIkJsaWFudMO6aWwiKT1UTElTVChBMSksIi4uIjsNCkNPREVTW2dhXSgiR27DqWFzIik9Ik0iLCJGIjsNCkNPREVTW2dhXSgiQ29udGFlIik9IkNLIiwiTEsiLCJXVCI7DQpDT0RFU1tnYV0oIsOBYmhhciIpPSJRTEYwOEMwMSIsIlFMRjA4QzAyIjsNCkRPTUFJTltnYV0oIkduw6lhcyIpPSIwMSI7DQpET01BSU5bZ2FdKCJDb250YWUiKT0iMDIiOw0KTUFQW2dhXSgiQ29udGFlIik9IkFCQ0QiOw0KVU5JVFNbZ2FdKCJEYW9pbmUgRMOtZmhvc3RhaXRoZSAxNSBibGlhbmEgZOKAmWFvaXMgYWd1cyBuw61vcyBzaW5lIik9IkRhb2luZSI7DQpVTklUU1tnYV0oIlLDoXRhIGTDrWZob3N0YcOtb2NodGEiKT0iQ8OpYXRhZMOhbiI7DQpSRUZQRVJJT0RbZ2FdKCJEYW9pbmUgRMOtZmhvc3RhaXRoZSAxNSBibGlhbmEgZOKAmWFvaXMgYWd1cyBuw61vcyBzaW5lIik9IiAiOw0KUkVGUEVSSU9EW2dhXSgiUsOhdGEgZMOtZmhvc3Rhw61vY2h0YSIpPSIgIjsNCkJBU0VQRVJJT0RbZ2FdKCJEYW9pbmUgRMOtZmhvc3RhaXRoZSAxNSBibGlhbmEgZOKAmW
FvaXMgYWd1cyBuw61vcyBzaW5lIik9IiAiOw0KQkFTRVBFUklPRFtnYV0oIlLDoXRhIGTDrWZob3N0YcOtb2NodGEiKT0iICI7DQpTT1VSQ0VbZ2FdPSJDZW50cmFsIFN0YXRpc3RpY3MgT2ZmaWNlLCBJcmVsYW5kIjsNCk5PVEVbZ2FdPSJOw7N0YSAtIEJow60gZmVhciBhbm4gZmFkw7MgYWd1cyBpcyDDqSBhaW5tIGEgYmjDrSBhaXIgbsOhIFPDqWFkbmEuIEdyw6lhc2HDrSBhYiBlYSDDqS4gQmjDrSB0aWdoIGJlYWcgZGVhcyBjbHV0aGFyIGFpZ2UgYWcgYnVuIGNudWljLCBhciB0aGFvYmggbmEgZm90aGFuYS4gQmjDrSBjYXRoYW9pciBzaMO6Z8OhaW4gYWlnZSBkbyBkaGVpbiBzw6kgZsOpaW4gZG8gZsOpaW4sIGFndXMgYmEgZ2huw6F0aCBsZWlzIHN1w60gaW50aSB1bSB0aHLDoXRobsOzbmEsIG51YWlyIGEgYmjDrW9kaCBvYmFpciBhbiBsYWUgY3LDrW9jaG5haXRoZSwgYWd1cyBudWFpciBhIHNodcOtb2RoIHPDqSBpbnRpIGJow61vZGggc8OpIGFyIGEgc2jDoXN0YWNodC4gQmjDrSBtZWFsYmjDs2cgbWluZSBhaWdlIGFyIGNyb2NoYWRoIGluIGFpY2UgbmEgdGluZSwgYWd1cyBhbm9pcyBhZ3VzIGFyw61zIGNodWlyZWFkaCBzw6kgYSBsw6FtaCBpbnRpIGFndXMgdGjDs2dhZGggc8OpIGzDoW4gYSBkaG9pcm4gZGVuIG1oaW4sIGFndXMgYmjDrW9kaCBzw6kgZGjDoSBjb2dhaW50IGFyIGEgc2h1YWltaG5lYXMuIEJow60gY3Jhbm4gw7psbCBhZyBmw6FzIGFyIGFuIGR0YW9iaCBhbXXigJkgZGUgZGhvcmFzIGFpZ2UsIGFndXMgbnVhaXIgYSBiaMOtb2RoIHRhcnQgYWlyIMOzIGJoZWl0aCBhZyBjb2dhaW50IG5hIG1pbmUsIGNodWlyZWFkaCBzw6kgbMOhbWggc2EgY2hyYW5uIHNhbiBhZ3VzIHRow7NnYWRoIHPDqSBjZWFubiBkZSBzbmEgaMO6bGxhaWJoLCBhZ3VzIGTigJlpdGhlYWRoIHPDqSDDqS4gTMOhIGTDoSByYWliaCBzw6kgYWcgZMOpYW5hbWggYnLDs2csIHRodWcgc8OpIGbDqSBuZGVhcmEgbsOhIHJhaWJoIGEgdGh1aWxsZWFkaCBsZWF0aGFpciBhaWdlLCBuw6EgYSB0aHVpbGxlYWRoIHNuw6F0aGEsIG7DoSBhIHRodWlsbGVhZGggY8OpaXJlYWNoLiBCaMOtIGFuIHRhb2liaMOtbiBkw6lhbmFjaCB0aHVhcyBhZ3VzIGFuIGdyZWltIGTDqWFuYWNoIGN1cnRoYSwgYWd1cyBuw61vcmJoIGZob2zDoWlyIGRvIGR1bCBhZ3VzIGFiaGFyIGRvIHNob2zDoXRoYXIgc3VsYSBiaGbDqWFkZmFkaCBzw6kgYSB0aHVpbGxlYWRoIGJyw7NnIGEgZGjDqWFuYW1oLiBEbyBnaGx1YWlzIHPDqSBhciBtYWlkaW4sIGFndXMgYmjDrSB0csOtIHNjaWxsaW5nZSDigJluYSBwaMOzY2EsIGFndXMgbsOtIHJhaWJoIHPDqSBhY2ggbcOtbGUgw7NuIGR0aWdoIG51YWlyIGEgYmh1YWlsIGR1aW5lIGJvY2h0IHVpbWUsIGEgZOKAmWlhcnJhaWRoIGTDqWFyY2EuIjsNClBSRUNJU0lPTltnYV0oIsOBYmhhciIsIlLDoXRhIGTDrWZob3N0YcOtb2NodGEiKT0xOw0KREFUQT0NCiIuLiIgMjIuNSAiLi4iICIuLiIgIi4uIiAiLi4iIA0KIi4uIiAiLi4iICIuLiIgIi4uIiAiLi4iICIuLiI7DQo="
        
    },
```

</details>


**Return:** Json-stat object.

<details>
<summary>
Json-stat object - Details
</summary>

```json
[
    {
        "class": "dataset",
        "dimension": {
            "Statistic": {
                "category": {
                    "index": [
                        "0",
                        "1"
                    ],
                    "label": {
                        "0": "Demographic Characteristics of Individuals0 (%)",
                        "1": "Demographic Characteristics of Individuals1 (%)"
                    },
                    "unit": {
                        "0": {
                            "decimals": 0,
                            "label": "%0",
                            "position": "end0"
                        },
                        "1": {
                            "decimals": 1,
                            "label": "%1",
                            "position": "end1"
                        }
                    }
                },
                "label": "Statistic"
            },
            "TLIST(H1)": {
                "category": {
                    "index": [
                        "2012",
                        "2013",
                        "2014",
                        "2015",
                        "2016",
                        "2017"
                    ],
                    "label": {
                        "2012": "2012",
                        "2013": "2013",
                        "2014": "2014",
                        "2015": "2015",
                        "2016": "2016",
                        "2017": "2017"
                    }
                },
                "label": "Year"
            },
            "Region": {
                "category": {
                    "index": [
                        "IE04",
                        "IE05",
                        "IE06"
                    ],
                    "label": {
                        "IE04": "Northern and Western",
                        "IE05": "Southern",
                        "IE06": "Eastern and Midland"
                    }
                },
                "label": "Region",
                "link": {
                    "enclosure": [
                        {
                            "type": "application/geo+json",
                            "href": "https://cdn.cso.ie/client/2.0.0/map/en/ie_nuts2.json"
                        }
                    ]
                }
            },
            "Deciles": {
                "category": {
                    "index": [
                        "-",
                        "01",
                        "02",
                        "03",
                        "04",
                        "05",
                        "06",
                        "07",
                        "08",
                        "09",
                        "10"
                    ],
                    "label": {
                        "10": "10th decile",
                        "-": "All deciles",
                        "01": "1st decile",
                        "02": "2nd decile",
                        "03": "3rd decile",
                        "04": "4th decile",
                        "05": "5th decile",
                        "06": "6th decile",
                        "07": "7th decile",
                        "08": "8th decile",
                        "09": "9th decile"
                    }
                },
                "label": "Deciles"
            }
        },
        "extension": {
            "matrix": "SIA50",
            "reasons": [],
            "language": "en",
            "contact": {
                "name": "Dr.John Murpy",
                "email": "census@cso.ie",
                "phone": "(+353) 21 4324 324"
            },
            "copyright": {
                "label": "Central Statistics Office, Ireland",
                "href": "http://www.cso.ie/"
            },
            "emergency": false,
            "official": true,
            "reservation": true,
            "archive": true,
            "analytical": true,
            "dependency": true
        },
        "id": [
            "Statistic",
            "TLIST(H1)",
            "Region",
            "Deciles"
        ],
        "label": "Demographic Characteristics of Individuals (%)",
        "note": [
            "en QNHS calendar quarter benchmarking began in February 2004.In November 2006 the following changes where made to variable descriptors.Unemployment Benefit changed to Jobseekers BenefitUnemployment Assistance changed to Jobseekers Assistance <A href=http://www.cso.ie/en/methods/labourmarket/> See Background Notes "
        ],
        "role": {
            "geo": [
                "Region"
            ],
            "metric": [
                "Statistic"
            ],
            "time": [
                "TLIST(H1)"
            ]
        },
        "size": [
            1,
            6,
            3,
            11
        ],
        "updated": "2019-04-26T11:00:00.000Z",
        "value": [
            999,
            11.2,
            11.5,
            9.1,
            9.8,
            8.3,
            8.5,
            3.8,
            100,
            11.6,
            10.7,
            10.5,
            12.3,
            10.5,
            9.2,
            9.5,
            8.2,
            6.2,
            100,
            8.4,
            900,
            12,
            11.2,
            11,
            8.5,
            7.7,
            9.2,
            7.9,
            10,
            10.6,
            10.9,
            11.8,
            14.9,
            11.7,
            9.8,
            10.2,
            9.7,
            8.8,
            6.9,
            100,
            8.5,
            7.5,
            8.8,
            9.9,
            8.7,
            9.5,
            10.3,
            10.8,
            11.9,
            14.1,
            100,
            100,
            12.6,
            10.8,
            16.6,
            10.1,
            11.2,
            11,
            8.6,
            11.1,
            10.5,
            11.7,
            9,
            8.3,
            7.1,
            4.5,
            100,
            15,
            11.8,
            11.3,
            11.6,
            12.3,
            10.1,
            8.4,
            6.9,
            7.5,
            5,
            100,
            10.4,
            11.8,
            11,
            10.9,
            9.2,
            10.1,
            10.1,
            10.1,
            8.9,
            7.4,
            100,
            7.9,
            8.1,
            8.8,
            8.8,
            9.7,
            9.9,
            10.5,
            11.1,
            13.6,
            11.6,
            100,
            12.8,
            12.3,
            12,
            9,
            11.4,
            9.9,
            11.1,
            8.8,
            7.3,
            5.4,
            100,
            10,
            11.8,
            10.1,
            11.5,
            9.3,
            9.7,
            11.2,
            9.2,
            10.2,
            7,
            100,
            9,
            8,
            9.2,
            9.3,
            10,
            10.2,
            8.8,
            11,
            10.9,
            13.8,
            100,
            12.9,
            12.9,
            13.8,
            13.3,
            9.2,
            8.5,
            9.8,
            7.3,
            7.8,
            4.5,
            100,
            10.3,
            11,
            10.3,
            10,
            12,
            9.9,
            9.7,
            10.2,
            10.3,
            6.3,
            100,
            8.8,
            8.3,
            8.4,
            8.8,
            8.9,
            10.6,
            10.3,
            10.8,
            10.6,
            14.5,
            100,
            12.1,
            14.4,
            10.9,
            9.9,
            10.4,
            13.1,
            9.5,
            8.3,
            6.1,
            5.1,
            100,
            10.4,
            10.4,
            12.6,
            12.3,
            9.6,
            8.6,
            9,
            11,
            9.5,
            6.6,
            100,
            8.9,
            8.1,
            8,
            8.5,
            10.1,
            9.9,
            10.9,
            9.9,
            11.7,
            14
        ],
        "version": "2.0"
    },
    {
        "class": "dataset",
        "dimension": {
            "Statistic": {
                "category": {
                    "index": [
                        "0",
                        "1"
                    ],
                    "label": {
                        "0": "Demographic Characteristics of Individuals0 (%) ga",
                        "1": "Demographic Characteristics of Individuals1 (%) ga"
                    },
                    "unit": {
                        "0": {
                            "decimals": 0,
                            "label": "%",
                            "position": "end"
                        },
                        "1": {
                            "decimals": 1,
                            "label": "%",
                            "position": "end"
                        }
                    }
                },
                "label": "Statistic"
            },
            "TLIST(H1)": {
                "category": {
                    "index": [
                        "2012",
                        "2013",
                        "2014",
                        "2015",
                        "2016",
                        "2017"
                    ],
                    "label": {
                        "2012": "2012",
                        "2013": "2013",
                        "2014": "2014",
                        "2015": "2015",
                        "2016": "2016",
                        "2017": "2017"
                    }
                },
                "label": "Year ga"
            },
            "Region": {
                "category": {
                    "index": [
                        "IE04",
                        "IE05",
                        "IE06"
                    ],
                    "label": {
                        "IE04": "Northern and Western ga",
                        "IE05": "Southern ga",
                        "IE06": "Eastern and Midland ga"
                    }
                },
                "label": "Region",
                "link": {
                    "enclosure": [
                        {
                            "type": "application/geo+json",
                            "href": "https://cdn.cso.ie/client/2.0.0/map/en/ie_nuts2.json"
                        }
                    ]
                }
            },
            "Deciles": {
                "category": {
                    "index": [
                        "-",
                        "01",
                        "02",
                        "03",
                        "04",
                        "05",
                        "06",
                        "07",
                        "08",
                        "09",
                        "10"
                    ],
                    "label": {
                        "10": "10th decile ga",
                        "-": "All deciles ga",
                        "01": "1st decile ga",
                        "02": "2nd decile ga",
                        "03": "3rd decile ga",
                        "04": "4th decile ga",
                        "05": "5th decile ga",
                        "06": "6th decile ga",
                        "07": "7th decile ga",
                        "08": "8th decile ga",
                        "09": "9th decile ga"
                    }
                },
                "label": "Deciles"
            }
        },
        "extension": {
            "matrix": "SIA50",
            "reasons": [],
            "language": "ga",
            "contact": {
                "name": "Dr.John Murpy",
                "email": "census@cso.ie",
                "phone": "(+353) 21 4324 324"
            },
            "copyright": {
                "label": "Central Statistics Office, Ireland",
                "href": "http://www.cso.ie/"
            },
            "emergency": false,
            "official": true,
            "reservation": true,
            "archive": true,
            "analytical": true,
            "dependency": true
        },
        "id": [
            "Statistic",
            "TLIST(H1)",
            "Region",
            "Deciles"
        ],
        "label": "Demographic Characteristics of Individuals (%) ga",
        "note": [
            "ga QNHS calendar quarter benchmarking began in February 2004.In November 2006 the following changes where made to variable descriptors.Unemployment Benefit changed to Jobseekers BenefitUnemployment Assistance changed to Jobseekers Assistance <A href=http://www.cso.ie/en/methods/labourmarket/> See Background Notes "
        ],
        "role": {
            "geo": [
                "Region"
            ],
            "metric": [
                "Statistic"
            ],
            "time": [
                "TLIST(H1)"
            ]
        },
        "size": [
            1,
            6,
            3,
            11
        ],
        "updated": "2019-04-26T11:00:00.000Z",
        "value": [
            999,
            11.2,
            11.5,
            9.1,
            9.8,
            8.3,
            8.5,
            3.8,
            100,
            11.6,
            10.7,
            10.5,
            12.3,
            10.5,
            9.2,
            9.5,
            8.2,
            6.2,
            100,
            8.4,
            900,
            12,
            11.2,
            11,
            8.5,
            7.7,
            9.2,
            7.9,
            10,
            10.6,
            10.9,
            11.8,
            14.9,
            11.7,
            9.8,
            10.2,
            9.7,
            8.8,
            6.9,
            100,
            8.5,
            7.5,
            8.8,
            9.9,
            8.7,
            9.5,
            10.3,
            10.8,
            11.9,
            14.1,
            100,
            100,
            12.6,
            10.8,
            16.6,
            10.1,
            11.2,
            11,
            8.6,
            11.1,
            10.5,
            11.7,
            9,
            8.3,
            7.1,
            4.5,
            100,
            15,
            11.8,
            11.3,
            11.6,
            12.3,
            10.1,
            8.4,
            6.9,
            7.5,
            5,
            100,
            10.4,
            11.8,
            11,
            10.9,
            9.2,
            10.1,
            10.1,
            10.1,
            8.9,
            7.4,
            100,
            7.9,
            8.1,
            8.8,
            8.8,
            9.7,
            9.9,
            10.5,
            11.1,
            13.6,
            11.6,
            100,
            12.8,
            12.3,
            12,
            9,
            11.4,
            9.9,
            11.1,
            8.8,
            7.3,
            5.4,
            100,
            10,
            11.8,
            10.1,
            11.5,
            9.3,
            9.7,
            11.2,
            9.2,
            10.2,
            7,
            100,
            9,
            8,
            9.2,
            9.3,
            10,
            10.2,
            8.8,
            11,
            10.9,
            13.8,
            100,
            12.9,
            12.9,
            13.8,
            13.3,
            9.2,
            8.5,
            9.8,
            7.3,
            7.8,
            4.5,
            100,
            10.3,
            11,
            10.3,
            10,
            12,
            9.9,
            9.7,
            10.2,
            10.3,
            6.3,
            100,
            8.8,
            8.3,
            8.4,
            8.8,
            8.9,
            10.6,
            10.3,
            10.8,
            10.6,
            14.5,
            100,
            12.1,
            14.4,
            10.9,
            9.9,
            10.4,
            13.1,
            9.5,
            8.3,
            6.1,
            5.1,
            100,
            10.4,
            10.4,
            12.6,
            12.3,
            9.6,
            8.6,
            9,
            11,
            9.5,
            6.6,
            100,
            8.9,
            8.1,
            8,
            8.5,
            10.1,
            9.9,
            10.9,
            9.9,
            11.7,
            14
        ],
        "version": "2.0"
    }
]

```
</details>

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

## Update Metadata
<details>
<summary>
Update Metadata - Details
</summary>

Update Metadata for specific PX-file

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxFileBuild_API.UpdateMetadata`

**Parameters:**  [Object] (for each Language)

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`MtrCode`  | String  | |The Matrix Code|
|`MtrOfficialFlag`  | String  || The Matrix Official Flag |
|`LngIsoCode`  | String  |`en*`| System ISO Language Code e.g. "en"|
|`MtrInput`  | JSON [object] || encoded "Base64" format |
|format|String|`px*`|`json-stat` or `px` or `csv`|
|`Dimension`  | Array [Object] || The Dimension list for each language|

*This default may vary depending on API configuration

`Dimension`

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|language|String|`en*`|LngIsoCode e.g. "en"|
|MtrTitle| String| | Matrix Title|
|FrqCode| String| | Frequency Code|
|FrqValue| String| | Frequency Value|
|MtrNote| String| | Matrix Note|
|CprValue| String| | Copyright Value|
|StatisticLabel| String| | Statistic Label|

*This example for "English"language 

**Example Parameters:**
<details>
<summary>
Example Parameters - Details
</summary>

```json
{
    
    "Data": {
        "MtrCode": "LRM14",
        "MtrOfficialFlag": true,
        "LngIsoCode": "en",
        "MtrInput": "data:text/x-pcaxis;base64,Q0hBUlNFVD0iQU5TSSI7DQpBWElTLVZFUlNJT049IjIwMTMiOw0KTEFOR1VBR0U9ImVuIjsNCkNSRUFUSU9OLURBVEU9IjIwMTkwNjE4IDE0OjU0IjsNCkRFQ0lNQUxTPTA7DQpNQVRSSVg9IkxSTTE0IjsNClNVQkpFQ1QtQVJFQT0iQ1BJUHJvZHVjdCI7DQpTVUJKRUNULUNPREU9MTsNCkRFU0NSSVBUSU9OPSJMaXZlIFJlZ2lzdGVyIEFjdGl2YXRpb24gUHJvZ3JhbW1lcyAoTnVtYmVyKSI7DQpUSVRMRT0iTGl2ZSBSZWdpc3RlciBBY3RpdmF0aW9uIFByb2dyYW1tZXMgKE51bWJlcikoVHlwZSBvZiBBY3RpdmlhdGlvbiBQcm9ncmFtbWUpIjsNCkNPTlRFTlRTPSJMaXZlIFJlZ2lzdGVyIEFjdGl2YXRpb24gUHJvZ3JhbW1lcyAoTnVtYmVyKSI7DQpVTklUUz0iTnVtYmVyIjsNClNUVUI9Ik1vbnRoIjsNCkhFQURJTkc9IlR5cGUgb2YgQWN0aXZpYXRpb24gUHJvZ3JhbW1lIjsNClZBTFVFUygiTW9udGgiKT0iMjAwN00wMSIsIjIwMDdNMDIiLCIyMDA3TTAzIiwiMjAwN00wNCIsIjIwMDdNMDUiLCIyMDA3TTA2IiwiMjAwN00wNyIsIjIwMDdNMDgiLCIyMDA3TTA5IiwiMjAwN00xMCIsIjIwMDdNMTEiLCIyMDA3TTEyIiwNCiIyMDA4TTAxIiwiMjAwOE0wMiIsIjIwMDhNMDMiLCIyMDA4TTA0IiwiMjAwOE0wNSIsIjIwMDhNMDYiLCIyMDA4TTA3IiwiMjAwOE0wOCIsIjIwMDhNMDkiLCIyMDA4TTEwIiwiMjAwOE0xMSIsIjIwMDhNMTIiLCIyMDA5TTAxIiwiMjAwOU0wMiIsDQoiMjAwOU0wMyIsIjIwMDlNMDQiLCIyMDA5TTA1IiwiMjAwOU0wNiIsIjIwMDlNMDciLCIyMDA5TTA4IiwiMjAwOU0wOSIsIjIwMDlNMTAiLCIyMDA5TTExIiwiMjAwOU0xMiIsIjIwMTBNMDEiLCIyMDEwTTAyIiwiMjAxME0wMyIsIjIwMTBNMDQiLA0KIjIwMTBNMDUiLCIyMDEwTTA2IiwiMjAxME0wNyIsIjIwMTBNMDgiLCIyMDEwTTA5IiwiMjAxME0xMCIsIjIwMTBNMTEiLCIyMDEwTTEyIiwiMjAxMU0wMSIsIjIwMTFNMDIiLCIyMDExTTAzIiwiMjAxMU0wNCIsIjIwMTFNMDUiLCIyMDExTTA2IiwNCiIyMDExTTA3IiwiMjAxMU0wOCIsIjIwMTFNMDkiLCIyMDExTTEwIiwiMjAxMU0xMSIsIjIwMTFNMTIiLCIyMDEyTTAxIiwiMjAxMk0wMiIsIjIwMTJNMDMiLCIyMDEyTTA0IiwiMjAxMk0wNSIsIjIwMTJNMDYiLCIyMDEyTTA3IiwiMjAxMk0wOCIsDQoiMjAxMk0wOSIsIjIwMTJNMTAiLCIyMDEyTTExIiwiMjAxMk0xMiIsIjIwMTNNMDEiLCIyMDEzTTAyIiwiMjAxM00wMyIsIjIwMTNNMDQiLCIyMDEzTTA1IiwiMjAxM00wNiIsIjIwMTNNMDciLCIyMDEzTTA4IiwiMjAxM00wOSIsIjIwMTNNMTAiLA0KIjIwMTNNMTEiLCIyMDEzTTEyIiwiMjAxNE0wMSIsIjIwMTRNMDIiLCIyMDE0TTAzIiwiMjAxNE0wNCIsIjIwMTRNMDUiLCIyMDE0TTA2IjsNClZBTFVFUygiVHlwZSBvZiBBY3RpdmlhdGlvbiBQcm9ncmFtbWUiKT0iQmFjayB0byB3b3JrIGFsbG93YW5jZSBzY2hlbWUgLSBlbXBsb3llZSBzdHJhbmQiLA0KIkJhY2sgdG8gd29yayBlbnRlcnByaXNlIGFsbG93YW5jZSBzY2hlbWUgLSBzZWxmIGVtcGxveWVkIHN0cmFuZCIsIlNob3J0LXRlcm0gZW50ZXJwcmlzZSBhbGxvd2FuY2UiLCJUb3RhbCBiYWNrIHRvIHdvcmsgcGF5bWVudHMiLA0KIk90aGVyIGFjdGl2YXRpb24gcHJvZ3JhbW1lcyAtIERTUCBwYXJ0LXRpbWUgam9iIGluY2VudGl2ZSIsIk90aGVyIGFjdGl2YXRpb24gcHJvZ3JhbW1lcyAtIFRVUyAtIGNvbW11bml0eSB3b3JrIHBsYWNlbWVudCBpbml0aWF0aXZlIiwiT3RoZXIgYWN0aXZhdGlvbiBwcm9ncmFtbWVzIC0gSm9iQnJpZGdlIiwNCiJUb3RhbCBvdGhlciBhY3RpdmF0aW9uIHByb2dyYW1tZXMiLCJDb21tdW5pdHkgZW1wbG95bWVudCBzY2hlbWVzIChleGNsdWRpbmcgc3VwZXJ2aXNvcnMpIiwiRkFTIGZ1bGwgdGltZSB0cmFpbmluZyBmb3IgdW5lbXBsb3llZCBwZW9wbGUiLA0KIkJhY2sgdG8gZWR1Y2F0aW9uIGNvdXJzZXMgLSB2b2NhdGlvbmFsIHRyYWluaW5nIG9wcG9ydHVuaXRpZXMgc2NoZW1lIChWVE9TKSIsIkJhY2sgdG8gZWR1Y2F0aW9uIGNvdXJzZXMgLSBiYWNrIHRvIGVkdWNhdGlvbiBhbGxvd2FuY2UgKEJURUEpIiwiVG90YWwgYmFjayB0byBlZHVjYXRpb24gY291cnNlcyIsDQoiVG90YWwgYWN0aXZhdGlvbiBwcm9ncmFtbWVzIjsNClRJTUVWQUwoIk1vbnRoIik9VExJU1QoTTEpLCIyMDA3MDEiLCIyMDA3MDIiLCIyMDA3MDMiLCIyMDA3MDQiLCIyMDA3MDUiLCIyMDA3MDYiLCIyMDA3MDciLCIyMDA3MDgiLCIyMDA3MDkiLCIyMDA3MTAiLCIyMDA3MTEiLCIyMDA3MTIiLCIyMDA4MDEiLCIyMDA4MDIiLCIyMDA4MDMiLCIyMDA4MDQiLCIyMDA4MDUiLCIyMDA4MDYiLCIyMDA4MDciLCIyMDA4MDgiLCIyMDA4MDkiLCIyMDA4MTAiLCIyMDA4MTEiLCIyMDA4MTIiLCIyMDA5MDEiLCIyMDA5MDIiLCIyMDA5MDMiLCIyMDA5MDQiLCIyMDA5MDUiLCIyMDA5MDYiLCIyMDA5MDciLCIyMDA5MDgiLCIyMDA5MDkiLCIyMDA5MTAiLCIyMDA5MTEiLCIyMDA5MTIiLCIyMDEwMDEiLCIyMDEwMDIiLCIyMDEwMDMiLCIyMDEwMDQiLCIyMDEwMDUiLCIyMDEwMDYiLCIyMDEwMDciLCIyMDEwMDgiLCIyMDEwMDkiLCIyMDEwMTAiLCIyMDEwMTEiLCIyMDEwMTIiLCIyMDExMDEiLCIyMDExMDIiLCIyMDExMDMiLCIyMDExMDQiLCIyMDExMDUiLCIyMDExMDYiLCIyMDExMDciLCIyMDExMDgiLCIyMDExMDkiLCIyMDExMTAiLCIyMDExMTEiLCIyMDExMTIiLCIyMDEyMDEiLCIyMDEyMDIiLCIyMDEyMDMiLCIyMDEyMDQiLCIyMDEyMDUiLCIyMDEyMDYiLCIyMDEyMDciLCIyMDEyMDgiLCIyMDEyMDkiLCIyMDEyMTAiLCIyMDEyMTEiLCIyMDEyMTIiLCIyMDEzMDEiLCIyMDEzMDIiLCIyMDEzMDMiLCIyMDEzMDQiLCIyMDEzMDUiLCIyMDEzMDYiLCIyMDEzMDciLCIyMDEzMDgiLCIyMDEzMDkiLCIyMDEzMTAiLCIyMDEzMTEiLCIyMDEzMTIiLCIyMDE0MDEiLCIyMDE0MDIiLCIyMDE0MDMiLCIyMDE0MDQiLCIyMDE0MDUiLCIyMDE0MDYiOw0KQ09ERVMoIlR5cGUgb2YgQWN0aXZpYXRpb24gUHJvZ3JhbW1lIik9IjAyIiwiMDMiLCIwNCIsIjA1IiwiMDYiLCIwNyIsIjA4IiwiMDkiLCIxMCIsIjExIiwiMTIiLCIxMyIsIjE0IiwiMTUiOw0KRE9NQUlOKCJUeXBlIG9mIEFjdGl2aWF0aW9uIFByb2dyYW1tZSIpPSJDMDMwNTZWMDM2OTEiOw0KU09VUkNFPSJDZW50cmFsIFN0YXRpc3RpY3MgT2ZmaWNlLCBJcmVsYW5kIjsNCk5PVEU9IkJhY2sgdG8gV29yayBhbGxvd2FuY2Ugc2NoZW1lIC0gRW1wbG95ZWUgc3RyYW5kOiBUaGlzIHNjaGVtZSB3YXMgY2xvc2VkIHRvIG5ldyBhcHBsaWNhdGlvbnMgZnJvbSAxc3QgTWF5IDIwMDkuIFNob3J0LXRlcm0gRW50ZXJwcmlzZSBBbGxvd2FuY2U6IFRoaXMgc2NoZW1lIHdhcyBpbnRyb2R1Y2VkIGZyb20gMXN0IE1heSAyMDA5LiBJdCBwcm92aWRlcyBpbW1lZGlhdGUgc3VwcG9ydCBmb3Igc29tZW9uZSBpbiByZWNlaXB0IG9mIEpvYnNlZWtlcnMgQmVuZWZpdCB3aG8gd2FudHMgdG8gc3RhcnQgYSBidXNpbmVzcy4gRkFTIEZ1bGwgVGltZSBUcmFpbmluZyBmb3IgVW5lbXBsb3llZCBQZW9wbGU6IFNwZWNpZmljIFNraWxscyBUcmFpbmluZy9Mb2NhbCBUcmFpbmluZyBpbml0aWF0aXZlL1RyYWluZWVzaGlwL1JldHVybiB0byBXb3JrIEJyZWFrZG93biBiZWNhbWUgYXZhaWxhYmxlIGZvciBBcHJpbCAyMDEyIExpdmUgUmVnaXN0ZXIgcmVsZWFzZS4gVm9jYXRpb25hbCBUcmFpbmluZyBPcHBvcnR1bml0aWVzIFNjaGVtZSAoVlRPUyk6IFZUT1MgZmlndXJlcyBhcmUgZXN0aW1hdGVkIGF0IDUsMDAwIGVhY2ggeWVhci4gQmFjayB0byBFZHVjYXRpb24gQWxsb3dhbmNlIChCVEVBKTogQlRFQSBmaWd1cmVzIGluY2x1ZGUgYWxsIHNjaGVtZXMgYnV0IHBhcnRpY2lwYW50cyBmcm9tIEpBICYgSkIgYXJlIG5vdCBlbnRpdGxlZCB0byBCVEVBIGR1cmluZyB0aGUgc3VtbWVyIGhvbGlkYXlzLiI7DQpEQVRBPQ0KIi4uIiAiLi4iIDAgODI2NSAyMDEgMCAwIDIwMSAyMjU5MSA4NDY1ICIuLiIgNzYwMSAxMjYwMSA1MjEyMyANCiIuLiIgIi4uIiAwIDgzMzEgMjAxIDAgMCAyMDEgMjI3NTIgODYyNiAiLi4iIDc1MzMgMTI1MzMgNTI0NDMgDQoiLi4iICIuLiIgMCA4NDI5IDIwMSAwIDAgMjAxIDIyNzI0IDkxNjggIi4uIiA3NDkyIDEyNDkyIDUzMDE0IA0KIi4uIiAiLi4iIDAgODUyNiAyMDEgMCAwIDIwMSAyMjY3MSA5MTgzICIuLiIgNzI0OSAxMjI0OSA1MjgzMCANCiIuLiIgIi4uIiAwIDg2MzggMjA3IDAgMCAyMDcgMjI2NDUgOTAyMyAiLi4iIDM0NzcgODQ3NyA0ODk5MCANCiIuLiIgIi4uIiAwIDg3OTEgMjA3IDAgMCAyMDcgMjI2NjMgODAxMCAiLi4iIDI0MzEgNzQzMSA0NzEwMiANCiIuLiIgIi4uIiAwIDg4MjggMjg1IDAgMCAyODUgMjI2NjMgNzIzNCAiLi4iIDIyOTAgNzI5MCA0NjMwMCANCiIuLiIgIi4uIiAwIDg4MjAgMjg1IDAgMCAyODUgMjIzNTYgNjk2MiAiLi4iIDUzNTUgMTIzNTUgNTA3NzggDQoiLi4iICIuLiIgMCA4ODU2IDI4NSAwIDAgMjg1IDIyMzA4IDg4MTQgIi4uIiA3NjQ4IDEyNjQ4IDUyOTExIA0KIi4uIiAiLi4iIDAgOTAxMCAyMTAgMCAwIDIxMCAyMDgwNSA5ODMyICIuLiIgNzkxOCAxMjkxOCA1Mjc3NSANCiIuLiIgIi4uIiAwIDkwOTEgMjEwIDAgMCAyMTAgMjEyNzIgOTg0NiAiLi4iIDc5MjQgMTI5MjQgNTMzNDMgDQoiLi4iICIuLiIgMCA5MTMzIDIxMCAwIDAgMjEwIDIwOTAxIDk2NjcgIi4uIiA3OTA3IDEyOTA3IDUyODE4IA0KIi4uIiAiLi4iIDAgOTA2OSAyMTAgMCAwIDIxMCAyMTE0MiA4ODM1ICIuLiIgNzg4MCAxMjg4MCA1MjEzNiANCiIuLiIgIi4uIiAwIDg5NTAgMjEwIDAgMCAyMTAgMjEyMzkgOTE2NyAiLi4iIDc4MzMgMTI4MzMgNTIzOTkgDQoiLi4iICIuLiIgMCA4OTcwIDIxMCAwIDAgMjEwIDIxMTU5IDkxODcgIi4uIiA3ODIzIDEyODIzIDUyMzQ5IA0KIi4uIiAiLi4iIDAgODkyNSAyMTAgMCAwIDIxMCAyMTIzMSA5NDMxICIuLiIgNzc3MCAxMjc3MCA1MjU2NyANCiIuLiIgIi4uIiAwIDg4ODYgMTk5IDAgMCAxOTkgMjExMTMgOTEyMiAiLi4iIDM0MDEgODQwMSA0NzcyMSANCiIuLiIgIi4uIiAwIDg4MTkgMTk5IDAgMCAxOTkgMjExNzggODY3MiAiLi4iIDI0NTYgNzQ1NiA0NjMyNCANCiIuLiIgIi4uIiAwIDg3NDYgMTk5IDAgMCAxOTkgMjEyOTUgNzQwMCAiLi4iIDIyODYgNzI4NiA0NDkyNiANCiIuLiIgIi4uIiAwIDg2NTggMTk5IDAgMCAxOTkgMjEwNzQgNjk3OCAiLi4iIDUzNjIgMTAzNjIgNDcyNzEgDQozNzg4IDQ2NjQgMCA4NDUyIDE5OSAwIDAgMTk5IDIwODc5IDg4MjcgIi4uIiA5NTEyIDE0NTEyIDUyODY5IA0KMzcxMCA0NjM3IDAgODM0NyAxODQgMCAwIDE4NCAyMDcyNiA5OTYwICIuLiIgOTc5NiAxNDc5NiA1NDAxMyANCjM2NDkgNDYyNCAwIDgyNzMgMTg0IDAgMCAxODQgMjE0MzkgMTA1NjcgIi4uIiAxMDg1NCAxNTg1NCA1NjMxNyANCjM1NTggNDYwNCAwIDgxNjIgMTk0IDAgMCAxOTQgMjE0MzkgOTkxNCAiLi4iIDExMjE1IDE2MjE1IDU1OTI0IA0KIi4uIiAiLi4iIDAgNzkwOCAxOTQgMCAwIDE5NCAyMjQ2OCA5MjY0ICIuLiIgMTE1MzQgMTY1MzQgNTYzNjggDQoiLi4iICIuLiIgMCA3NjEzIDIxMCAwIDAgMjEwIDIxMDcxIDkzMjAgIi4uIiAxMTY0MiAxNjY0MiA1NDg1NiANCiIuLiIgIi4uIiAwIDc0MjIgMTk0IDAgMCAxOTQgMjA5NzQgOTU4NyAiLi4iIDExNjM2IDE2NjM2IDU0ODEzIA0KIi4uIiAiLi4iIDAgNzI0OCAxNzYgMCAwIDE3NiAyMTAxNSA5NTQ5ICIuLiIgMTE2NDYgMTY2NDYgNTQ2MzQgDQoiLi4iICIuLiIgMCA3MjA5IDE3NiAwIDAgMTc2IDIxMDAzIDkwMDAgIi4uIiA5MDI1IDE0MDI1IDUxNDEzIA0KIi4uIiAiLi4iIDAgNzIyMyAxNzYgMCAwIDE3NiAyMTEwMiA4NDI5ICIuLiIgNDc1MiA5NzUyIDQ2NjgyIA0KIi4uIiAiLi4iIDAgNzI3OCAxNzYgMCAwIDE3NiAyMTIyOSA3NTg3ICIuLiIgMzQzMyA4NDMzIDQ0NzAzIA0KMjUzMyA0MzEwIDQ0MiA3Mjg1IDE3NiAwIDAgMTc2IDIxMjc0IDcwMzMgIi4uIiAzNDA2IDg0MDYgNDQxNzQgDQoyMzg0IDQzMzIgNjEwIDczMjYgMTc2IDAgMCAxNzYgMjEyOTkgOTIwNSAiLi4iIDExMjE5IDE2MjE5IDU0MjI1IA0KMjIxMiA0NDA1IDgxOCA3NDM1IDE3MyAwIDAgMTczIDIxNDgxIDExMjE2ICIuLiIgMTg3ODEgMjM3ODEgNjQwODYgDQoyMDg4IDQ0ODkgMTAzMyA3NjEwIDE3MyAwIDAgMTczIDIxODExIDEyNjczICIuLiIgMjA0MTggMjU0MTggNjc2ODUgDQoyMDEyIDQ1OTEgMTE1MiA3NzU1IDE3MyAwIDAgMTczIDIyMDc4IDEyMzU0ICIuLiIgMjA4MDggMjU4MDUgNjgxNjUgDQoxODgxIDQ3MDcgMTE5NSA3NzgzIDE3MyAwIDAgMTczIDIxNjc5IDExMjIxICIuLiIgMjA4MTAgMjU4MTAgNjY2NjYgDQoxNzY5IDQ5MDkgMTMxNCA3OTkyIDE3MyAwIDAgMTczIDIxNjc1IDEwODk3ICIuLiIgMjEwOTEgMjYwOTEgNjY4MjggDQoxNjQ2IDUxMzcgMTM5MyA4MTc2IDE3MyAwIDAgMTczIDIxNTI1IDExNzYyICIuLiIgMjEwOTYgMjYwOTYgNjc3MzIgDQoxNTQzIDUzNzQgMTQ4MyA4NDAwIDE1OCAwIDAgMTU4IDIxNTQ1IDExODQ4ICIuLiIgMjA5ODMgMjU5ODMgNjc5MzQgDQoxNDY4IDU2NDYgMTU1MiA4NjY2IDE1OCAwIDAgMTU4IDIxNjc0IDExNjM5ICIuLiIgMTUzMjIgMjAzMjIgNjI0NTkgDQoxMzg5IDU5NTYgMTU5OCA4OTQzIDE1OCAwIDAgMTU4IDIxNTYyIDEwNTA2ICIuLiIgNzM1MSAxMjM1MSA1MzUyMCANCjEyODIgNjM4NSAxNjAzIDkyNzAgMTU4IDAgMCAxNTggMjE3ODYgODg1MyAiLi4iIDQ1OTggOTU5OCA0OTY2NSANCjExOTggNjY0NiAxNTYwIDk0MDQgMTU4IDAgMCAxNTggMjE2MzggNzk0NiAiLi4iIDM5ODUgODk4NSA0ODEzMSANCjEwOTcgNjkwNCAxNTUwIDk1NTEgMTU4IDAgMCAxNTggMjE2MjggOTEzNCAiLi4iIDEzMjkyIDE4MjkyIDU4NzYzIA0KOTgyIDcyNDEgMTUyMiA5NzQ1IDE2MSAwIDAgMTYxIDIxNDYzIDEwNzE3ICIuLiIgMjI0NjggMjc0NjggNjk1NTQgDQo5MDYgNzcxMiAxNDc4IDEwMDk2IDE2MSAwIDAgMTYxIDIxNTYyIDExMDExICIuLiIgMjQ2ODYgMjk2ODYgNzI1MTYgDQo4NTEgNzk1OCAxMzY0IDEwMTczIDE2MSAwIDAgMTYxIDIxNjIxIDEwNTA0ICIuLiIgMjUwMzIgMzAwMzIgNzI0OTEgDQo3ODYgODIzOCAxMjQ1IDEwMjY5IDE2MSAwIDAgMTYxIDIxODI0IDg2NjAgIi4uIiAyNTA1MCAzMDA1MCA3MDk2NCANCjcxNSA4NDM2IDEyMDAgMTAzNTEgMTYxIDAgMCAxNjEgMjE4NjcgODQyMiAiLi4iIDI0OTY3IDI5OTY3IDcwNzY4IA0KNjMyIDg3ODkgMTIwNiAxMDYyNyAxNjEgMCAwIDE2MSAyMTgyMiA4NjYzICIuLiIgMjQ3NDkgMjk3NDkgNzEwMjIgDQo1NzIgOTE0OCAxMjE1IDEwOTM1IDE2MSAwIDAgMTYxIDIxOTY4IDg3OTEgIi4uIiAyNDM3NiAyOTM3NiA3MTIzMSANCjUyNiA5NDE0IDEyMjIgMTExNjIgMTYxIDAgMCAxNjEgMjE5NzggOTgwOSAiLi4iIDE3NzczIDIyNzczIDY1ODgzIA0KNDgwIDk2MDEgMTIyOSAxMTMxMCAxNjEgMCAwIDE2MSAyMTkzNyA5NDA3ICIuLiIgNjQ3MiAxMTQ3MiA1NDI4NyANCjQwNSA5OTIzIDEyNzYgMTE2MDQgMTYxIDc2IDI5MiA1MjkgMjE5NzUgODIyMyAiLi4iIDM3MTUgODcxNSA1MTA0NiANCjM2MCAxMDA3OCAxMjgzIDExNzIxIDE2MSAzMTEgODI1IDEyOTcgMjE4NzcgNzA3OCAiLi4iIDMzMzUgODMzNSA1MDMwOCANCjI4MiAxMDE5MiAxMjY5IDExNzQzIDE2MSA4MjUgMTU4NyAyNTczIDIxOTI4IDg1MjAgIi4uIiAxODQ0MCAyMzQ0MCA2ODIwNCANCjI0MCAxMDM1OSAxMjMzIDExODMyIDE5MCAxMzM3IDIxODUgMzcxMiAyMTk1OCA5MzEzICIuLiIgMjQ1NDIgMjk1NDIgNzYzNTcgDQoyMTAgMTA1NjAgMTI3MCAxMjA0MCAxOTAgMTgxMSAyODc5IDQ4ODAgMjIyODYgOTgxNyAiLi4iIDI1NDcwIDMwNDcwIDc5NDkzIA0KMTgyIDEwNzUxIDEyOTQgMTIyMjcgMTkwIDIxMDMgMzUwNyA1ODAwIDIyNTg5IDk5OTEgIi4uIiAyNTcwMCAzMDcwMCA4MTMwNyANCjE2MiAxMDc3MiAxMjAxIDEyMTM1IDE5MCAyMzM3IDM0NjkgNTk5NiAyMjI5OCA5MDAxICIuLiIgMjU2NDYgMzA2NDYgODAwNzYgDQoxMzcgMTA4NDMgMTE2NSAxMjE0NSAxOTAgMjgxNCAzNzYyIDY3NjYgMjE5NzAgOTAyMiAiLi4iIDI1NDI0IDMwNDI0IDgwMzI3IA0KMTAyIDEwOTc4IDExNjcgMTIyNDcgMTkwIDMyMDEgNDI5MSA3NjgyIDIxODEyIDk1MzUgIi4uIiAyNTE2NCAzMDE2NCA4MTQ0MCANCjgwIDExMDY1IDExMzUgMTIyODAgMTkzIDM2OTcgNDU5NCA4NDg0IDIxNzg3IDk2MTEgIi4uIiAyNDk5OSAyOTk5OSA4MjE2MSANCjQ5IDExMTk0IDExNzkgMTI0MjIgMTkzIDQxMDIgNDg3MiA5MTY3IDIxNzcwIDk4MzMgIi4uIiAxODM3MyAyMzM3MyA3NjU2NSANCjQ0IDExMDYyIDExNzUgMTIyODEgMTkwIDQzNjMgNDg5OSA5NDUyIDIxNTQ1IDg3ODMgIi4uIiA0ODU1IDk4NTUgNjE5MTYgDQo0MyAxMTA0NyAxMTU0IDEyMjQ0IDE5MCA0NDczIDQ5OTUgOTY1OCAyMTQ1OSA3MzU2ICIuLiIgMzUyOSA4NTI5IDU5MjQ2IA0KMzggMTEwMjMgMTE1NiAxMjIxNyAxOTAgNDQ4NiA0ODE5IDk0OTUgMjEzMjUgNjMwNSAiLi4iIDM0MDcgODQwNyA1Nzc0OSANCjMyIDEwOTY1IDExNDUgMTIxNDIgMTkwIDQ0MzIgNDg5MiA5NTE0IDIxMjQzIDg1NzYgIi4uIiAxNjk3NCAyMTk3NCA3MzQ0OSANCjI1IDEwOTE5IDExMzEgMTIwNzUgMTkwIDQ0OTEgNTIzNiA5OTE3IDIxMTc0IDk3MDcgIi4uIiAyMzc0NyAyODc0NyA4MTYyMCANCjIxIDEwODg0IDExMzggMTIwNDMgMjE1IDQ1MjIgNTUwMyAxMDI0MCAyMTEwMiA5ODU3ICIuLiIgMjU4MTkgMzA4MTkgODQwNjEgDQoxOCAxMDgxMSAxMDY2IDExODk1IDIxNSA0NTQzIDU1MzIgMTAyOTAgMjEwODEgOTMxOCAiLi4iIDI1ODg2IDMwODg2IDgzNDcwIA0KMTQgMTA4MTIgMTAwMiAxMTgyOCAyMTUgNDUxMCA1NTY1IDEwMjkwIDIxMDYzIDkzNDYgIi4uIiAyNTgwNSAzMDgwNSA4MzMzMiANCjEzIDEwNzQ3IDk4OCAxMTc0OCAyMTUgNDYwMSA1ODMyIDEwNjQ4IDIxMDc1IDkzNzkgIi4uIiAyNTU3MSAzMDU3MSA4MzQyMSANCjEzIDEwNjUwIDk4NiAxMTY0OSAyMTUgNDgzOSA1OTQ4IDExMDAyIDIxMTcyIDkyNTAgIi4uIiAyNzI5NiAzMjI5NiA4NTM2OSANCjEzIDEwNDg1IDEwMjcgMTE1MjUgMjU2IDQ4MzcgNjAzMCAxMTEyMyAyMTE4OCA5Mzc2ICIuLiIgMjc4MzAgMzI4MzAgODYwNDIgDQoxNiAxMDQwNiAxMDQxIDExNDYzIDI1OCA1MDU5IDYxMzcgMTE0NTQgMjEyNTIgOTM5NSAiLi4iIDE3ODMwIDIyODMwIDc2Mzk0IA0KMTUgMTAzMjUgOTk4IDExMzM4IDI1OCA1NDQ4IDU5MzQgMTE2NDAgMjExNDQgODYwNSAiLi4iIDg4MzcgMTM4MzcgNjY1NjQgDQoxNCAxMDQxMyA5NjIgMTEzODkgMjU4IDU3NjggNTQ4OCAxMTUxNCAyMTM0MSA3MzI1ICIuLiIgNzA3NyAxMjA3NyA2MzY0NiANCjEzIDEwMzc3IDg4OCAxMTI3OCAyNTggNjMwMSA1MzA5IDExODY4IDIxNDI2IDY0MjIgIi4uIiA2MzkyIDExMzkyIDYyMzg2IA0KMTIgMTAyNTkgODIzIDExMDk0IDE3MiA2NzQwIDU2MDMgMTI1MTUgMjE1NjAgODA3OSAiLi4iIDE3NzAyIDIyNzAyIDc1OTUwIA0KMTIgMTAyNjkgNzA4IDEwOTg5IDI0MyA2ODQ5IDYxNzQgMTMyNjYgMjE4MDYgOTE0NSAiLi4iIDI0NDMyIDI5NDMyIDg0NjM4IA0KMTEgMTAxNTIgNjQwIDEwODAzIDMxMyA2ODQ5IDYxNzQgMTMzMzYgMjIyMzggOTE5OSAiLi4iIDI1MTYyIDMwMTYyIDg1NzM4IA0KMTEgMTAwOTggNTgzIDEwNjkyIDMxMiA3MTA4IDY0ODMgMTM5MDMgMjI1NzUgODk5NiAiLi4iIDI0OTk2IDI5OTk2IDg2MTYyIA0KOSAxMDE2MCA0ODggMTA2NTcgMjk2IDcxMTkgNjQ0MCAxMzg1NSAyMjUxMiA4Mjc2ICIuLiIgMjQ3MjggMjk3MjggODUwMjggDQo5IDEwMjEyIDQ2OSAxMDY5MCAyODUgNzI3MiA2NTQxIDE0MDk4IDIyNzI5IDgyNzYgIi4uIiAyNDMyNiAyOTMyNiA4NTExOSANCjggMTAyNzAgNDk4IDEwNzc2IDMxNyA3MzU1IDY1OTkgMTQyNzEgMjI4MzIgODYxNCAiLi4iIDIzODQzIDI4ODQzIDg1MzM2IA0KNyAxMDQwNiA1MTggMTA5MzEgMzIyIDc0MTkgNjc1MCAxNDQ5MSAyMjk2MSA4NzIzICIuLiIgMjMzMzUgMjgzMzUgODU0NDEgDQo2IDEwNDE5IDU0NiAxMDk3MSAzNDMgNzM3OSA2OTc3IDE0Njk5IDIzMTQyIDc0NzUgIi4uIiAxMzMwMCAxODMwMCA3NDU4NyANCjYgMTA1MTcgNTU4IDExMDgxIDMxOSA3MzAwIDY3ODIgMTQ0MDEgMjMxNzAgNzA0OCAiLi4iIDUwMDkgMTAwMDkgNjU3MDk7DQo=",
        "format": "px",
        "Dimension": [
            {
                "LngIsoCode": "en",
                "MtrTitle": "Live Register Activation Programmes (Number)",
                "FrqCode": "TLIST(M1)",
                "FrqValue": "Month",
                "MtrNote": "",
                "CprValue": "Central Statistics Office, Ireland",
                "StatisticLabel": "Statistic"
            }
        ]
    }
}
```
</details>

**Return:** String with value of `success`

</details>

<hr>

## Update Data
<details>
<summary>
Update Data - Details
</summary>

Update Data for specific PX-file and associated Data CSV file.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxFileBuild_API.Update`

**Parameters:**  [Object] (for each Language)

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LngIsoCode`  | String  |`en*`| System ISO Language Code e.g. "en"|
|`MtrInput`  | JSON [object] || encoded "Base64" format |
|format|String|`px*`|`json-stat` or `px` or `csv`|
|`Period`  | Array [`Object`] || The Period list|
|`data`  | `string] || CSV file string value|

*This default may vary depending on API configuration

`Period`

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|PrdCode| String| | Period Code |
|PrdValue| String| |  Period Value|

*This example for "English" language 

**Example Parameters:**
<details>
<summary>
Example Parameters - Details
</summary>

```json
 {
        "MtrInput": "data:application/octet-stream;base64,Q0hBUlNFVD0iQU5TSSI7DQpBWElTLVZFUlNJT049IjIwMDYiOw0KTEFOR1VBR0U9ImVuIjsNCkNSRUFUSU9OLURBVEU9IjIwMTkwNTE2IDE1OjI1IjsNCkRFQ0lNQUxTPTE7DQpTSE9XREVDSU1BTFM9MTsNCk1BVFJJWD0iU1BRMjMiOw0KU1VCSkVDVC1BUkVBPSJDZW5zdXMgb2YgUG9wdWxhdGlvbiI7DQpTVUJKRUNULUNPREU9IkEwMSI7DQpUSVRMRT0iUGVyc29ucyBhZ2VkIDE1IHllYXJzIGFuZCBvdmVyIHdobyBwYXJ0aWNpcGF0ZSBpbiBzcG9ydCBhbmQvb3IgcGh5c2ljYWwiDQoiYWN0aXZpdHkgKCUpIGJ5IFR5cGUgb2YgU3BvcnQsIFByaW5jaXBhbCBFY29ub21pYyBTdGF0dXMgYW5kIFF1YXJ0ZXIiOw0KQ09OVEVOVFM9IlBlcnNvbnMgYWdlZCAxNSB5ZWFycyBhbmQgb3ZlciB3aG8gcGFydGljaXBhdGUgaW4gc3BvcnQgYW5kL29yIHBoeXNpY2FsIGFjdGl2aXR5ICglKSI7DQpVTklUUz0iJSI7DQpTVFVCPSJUeXBlIG9mIFNwb3J0IiwiUHJpbmNpcGFsIEVjb25vbWljIFN0YXR1cyI7DQpIRUFESU5HPSJRdWFydGVyIjsNClZBTFVFUygiVHlwZSBvZiBTcG9ydCIpPSJTd2ltbWluZyIsIkN5Y2xpbmciLCJBdGhsZXRpY3MiOw0KVkFMVUVTKCJQcmluY2lwYWwgRWNvbm9taWMgU3RhdHVzIik9IkF0IHdvcmsiLCJVbmVtcGxveWVkIiwiU3R1ZGVudCI7DQpWQUxVRVMoIlF1YXJ0ZXIiKT0iMjAxM1EyIjsNCkNPREVTKCJUeXBlIG9mIFNwb3J0Iik9IjAyIiwiMDMiLCIwNCI7DQpDT0RFUygiUHJpbmNpcGFsIEVjb25vbWljIFN0YXR1cyIpPSIxIiwiMiIsIjMiOw0KQ09ERVMoIlF1YXJ0ZXIiKT0iMjAxM1EyIjsNCkRPTUFJTigiVHlwZSBvZiBTcG9ydCIpPSJTUFNQT1JUIjsNCkRPTUFJTigiUHJpbmNpcGFsIEVjb25vbWljIFN0YXR1cyIpPSJDTkpPQlMiOw0KTEFTVC1VUERBVEVEPSIyMDE1MDMxOSAxMTo1MiI7DQpTT1VSQ0U9IkNlbnRyYWwgU3RhdGlzdGljcyBPZmZpY2UsIElyZWxhbmQiOw0KREFUQUJBU0U9IlN0YXRCYW5rIElyZWxhbmQiOw0KUkVGUEVSSU9EPSIgIjsNCkJBU0VQRVJJT0Q9IiAiOw0KREFUQT0NCjEzLjYgIi4uIiA5LjUgMTUuMiAxNS45IDcuMiAxMi4yIDYuMSA4Ljg7",
        "format": "px",
        
                "Period": [
                    {
                        "PrdCode": "2013Q3",
                        "PrdValue": "2013Q3"
                    }
                ]
            
        ,
        "Data": "Statistic,Quarter,SPSPORT,CNJOBS,Value,
            29797791,2013Q3,02,2,1.1,
            29797791,2013Q3,02,3,3.3,
            29797791,2013Q3,03,1,4.4,
            29797791,2013Q3,03,2,5.5,
            29797791,2013Q3,03,3,6.6,
            29797791,2013Q3,04,1,7.7,
            29797791,2013Q3,04,2,7.8,
            29797791,2013Q3,02,1,11.1,
            29797791,2013Q3,04,3,77.9,
            29797791,2013Q2,02,1,11.3,
            29797791,2013Q2,04,3,77.3"
    },
    "id": "2"
}
```
</details>

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>
