Skip to content
Search or jump to…

Pull requests
Issues
Marketplace
Explore
 
@neilfromcork 
Learn Git and GitHub without any code!
Using the Hello World guide, you’ll start a branch, write comments, and open a pull request.


3
41CSOIreland/PxStat
 Code Issues 0 Pull requests 0 Wiki Security Insights
Compare: API PxFileBuild
Showing  with 1,806 additions and 1,666 deletions.
 285  API-PxFileBuild.md 
@@ -140,295 +140,12 @@ Return: PX-File - Details
`".." ".." ".." `
`".." ".." ".." `
`".." ".." "..";`
`","CsvTemplate":""MATRIXTITLE CODE","MATRIXFREQUENCYVALUE(TLIST(A1)) CODE","CLASSIFICATIONSDX13VALUE(CLASSIFICATIONSDX13CODE) CODE"," VALUE""}`
`"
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
 