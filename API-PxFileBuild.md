
## Create
<details>
<summary>
Create- Details
</summary>

Create a PX-file

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxBuild_API.Create`

**Parameters:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`MtrCode`  | String  | |The Matrix Code |
|`MtrOfficialFlag`  | String  || The Matrix Official Flag Code |
|`FrqCode`  | String  | | The Frequency |
|`CprCode`  | String  || The Copyright Code |
|`Dimension`  | Dimension|| Dimension object array (see below) |

**Dimension:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LngIsoCode`  | String  | |Language ISO Code |
|`MtrTitle`  | String  | |Matrix Title |
|`MtrNote`  | String  | |Notes |
|`Classification`  | Classification Object array | |Classification objects (see below)|
|`Statistic`  | Statistic Object array| |Statistic Objects (see below) |
|`Frequency`  | Frequency Object | |Frequency Object(see below) |
|`StatisticLabel`  | String  | |Label for statistics |

**Classification:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`ClsCode`  | String  | |Classification Code |
|`ClsValue`  | String  | |Classification Value |
|`ClsGeoUrl`  | String  | |Classification Geo url |
|`Variable`  | Object array| |Variables (see below)|


**Variable:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`VrbCode`  | String  | |Variable Code |
|`VrbValue`  | String  | |Variable Value |

**Statistic:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SttCode`  | String  | |Statistic Code |
|`SttValue`  | String  | |Statistic Name|
|`SttUnit`  | String  | |Unit of measurement for the data point e.g number, percent, kg |
|`SttDecimal`  | Integer| |Number of decimal places in the data point|

**Frequency:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`FrqValue`  | String  | |Statistic Code |
|`Period`  | Object Array| |List of Period objects (see below)|

**Period:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`PrdCode`  | String  | |Period Code |
|`PrdValue`  | String  | |Period Name|

**Example Parameters:**
<details>
<summary>
Example Parameters - Details
</summary>

```json
{
    "jsonrpc": "2.0",
    "method": "PxStat.Build.PxBuild_API.Create",
    "params": {
        "MtrCode": "TEST",
        "MtrOfficialFlag": true,
        "FrqCode": "TLIST(A1)",
        "CprCode": "CSO",
        "Dimension": [
            {
                "LngIsoCode": "en",
                "MtrTitle": "test title",
                "MtrNote": "My note",
                "Classification": [
                    {
                        "ClsCode": "C02196V04140",
                        "ClsValue": "Region",
                        "ClsGeoUrl": "https://cdn.cso.ie/client/2.0.0/map/en/ie_nuts2.json",
                        "Variable": [
                            {
                                "VrbCode": "IE04",
                                "VrbValue": "Northern and Western"
                            },
                            {
                                "VrbCode": "IE05",
                                "VrbValue": "Southern"
                            },
                            {
                                "VrbCode": "IE06",
                                "VrbValue": "Eastern and Midland"
                            }
                        ]
                    }
                ],
                "Statistic": [
                    {
                        "SttCode": "001",
                        "SttValue": "My stat",
                        "SttUnit": "%",
                        "SttDecimal": "0"
                    }
                ],
                "Frequency": {
                    "FrqValue": "FVAL",
                    "Period": [
                        {
                            "PrdCode": "2018",
                            "PrdValue": "2018"
                        },
                        {
                            "PrdCode": "2019",
                            "PrdValue": "2019"
                        }
                    ]
                },
                "StatisticLabel": "Statistic"
            }
        ]
    },
    "id": "2"
}
```
</details>

**Return:** Px File

</details>

<hr>



## Update
<details>
<summary>
Update- Details
</summary>

Update a px file

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxBuild_API.Update`

**Parameters:**  [Object] 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`MtrInput`  | String  | |Px file as a string (Base64 Encoded)|
|`format`  | String  || "px" or "json"|
|`FrqValueTimeval`  | String  || Where there is no TIMEVAL in the px file, this indicates which dimension is for time|
|`FrqCodeTimeval`  | String || Where there is no TIMEVAL in the px file, this indicates the Frequency Code. Must conform to TIMEVAL in https://www.scb.se/globalassets/vara-tjanster/px-programmen/px-file_format_specification_2013.pdf|
|`MtrOfficialFlag`  | boolean || Indicates if this is an Official Statistic|
|`CprCode`  | String || Copyright code (where it needs to be amended)|
|`MtrCode`  | String|| Matrix code (where it needs to be amended)|
|`Dimension`  | Array [Object] || There will be one dimension per language in the px file|

**Dimension:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LngIsoCode`  | String  | |Language ISO Code |
|`MtrTitle`  | String  | |Matrix Title |
|`MtrNote`  | String  | |Notes |
|`Classification`  | Classification Object array | |Classification objects (see below)|
|`Frequency`  | Frequency Object | |Frequency Object(see below) |
|`StatisticLabel`  | String  | |Label for statistics |


**Frequency:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`FrqValue`  | String  | |Statistic Code |
|`Period`  | Object Array| |List of Period objects (see below)|

**Period:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`PrdCode`  | String  | |Period Code |
|`PrdValue`  | String  | |Period Name|

**Classification:**  [Object]

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`ClsCode`  | String  | |Classification Code |
|`ClsGeoUrl`  | String  | |Classification Geo url |

**Data:**  [Object array] Note - Each item represents an individual data point that is being added/amended. Each data point will have one statistic and one time period and one or more classifications. The number of items in the object will therefore depend on the number of classifications in the matrix. 

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`_Statistic Code_`  | String  | |The value corresponding to _Statistic Code_ |
|`_Frequency Code_`  | String  | |The value corresponding to _Frequency Code_|
|`_Classification Code_`  | String  | |The variable value corresponding to _Classification Code_ for this data point|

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

## ReadTemplate
<details>
<summary>
Validate Period- Details
</summary>

Validate Period for Matrix Properties

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxBuild_API.Read`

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

## Read 
<details>
<summary>
 