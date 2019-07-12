[Home](Home) / [API](API) / [Cube](API-Cube)

### Reading data collection, Dataset, Metadata, Pre Dataset and Pre Metadata from Matrix. The API Cube Methods list with Parameters, Return examples.

## Read Collection
<details>
<summary>
Read Collection - Details
</summary>

Returns a Collection of JsonStat items. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Anonymous` 

**Privilege :** `N/A` 

**Method:** `PxStat.Data.Cube_API.ReadCollection`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`language`  | String  | null or empty |ISO Language Code  |
|`dateFrom` | Date  ('YYYY-MM-DD')  | null or empty | Date from details |

**Return:** `json`

The Json format follow the JSON-Stat schema. Please refer to JSON-stat documentation. An example (containing just one dataset) is shown below:

```json
{
    "class": "collection",
    "link": {
        "item": [
            {
                "class": "dataset",
                "extension": {
                    "copyright": {
                        "label": "Central Statistics Office, Ireland",
                        "href": "https://www.cso.ie"
                    },
                    "emergency": true,
                    "language": "en",
                    "matrix": "LRM14"
                },
                "href": "https://data.cso.ie/data/LRM14",
                "label": "Live Register Activation Programmes (Number)",
                "updated": "2019-06-18T14:54:35Z"
            },
            {
                "class": "dataset",
                "extension": {
                    "copyright": {
                        "label": "Central Statistics Office, Ireland",
                        "href": "https://www.cso.ie"
                    },
                    "emergency": true,
                    "language": "en",
                    "matrix": "NQQ36"
                },
                "href": "https://data.cso.ie/data/NQQ36",
                "label": "Gross Domestic Product and Gross National Product",
                "updated": "2019-06-20T13:31:36Z"
            }
        ]
    },
    "version": "2.0"
}
```
</details>

<hr>

## Read Dataset
<details>
<summary>
Read Dataset - Details
</summary>

Reads a live dataset based on specific criteria. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Anonymous` 

**Privilege :** `N/A` 

**Method:** `PxStat.Data.Cube_API.ReadDataset`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|matrix | String| | Matrix Code|
|release|Int|null|Release Code|
|language|String|`en*`|LngIsoCode e.g. "en"|
|format|String|`json-stat*`|`json-stat` or `px` or `csv`|
|role|JSON-stat role|null|See JSON-stat documentation|
|dimension|JSON-stat dimension|null| See JSON-stat documentation|
|m2m|boolean|true|m2m |

These defaults may vary depending on API configuration.

An example request call with the parameter:
```json
{
    "jsonrpc": "2.0",
    "method": "PxStat.Data.Cube_API.ReadDataset",
    "params": {
        "matrix": "LRM14",
        "language": "en",
        "format": "json-stat",
        "m2m": false
    },
    "id": "2"
}
```

**Return:** `json-stat` or `px` or `csv` depending on the chosen `format` input parameter
</details>

<hr>

## Read Metadata
<details>
<summary>
Read Metadata - Details
</summary>

Reads the metadata for a live dataset based on specific criteria. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Anonymous` 

**Privilege :** `N/A` 

**Method:** `PxStat.Data.Cube_API.ReadMetadata`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|matrix | String| | Matrix Code|
|release|Int|null|Release Number|
|format|String|`json-stat*`|`json-stat` or `px` or `csv`|
|language|String|`en*`|LngIsoCode e.g. "en"|
|role|JSON-stat role|null|See JSON-stat documentation|
|dimension|JSON-stat dimension|null| See JSON-stat documentation|
|m2m|boolean|true|m2m |

*This default may vary depending on API configuration

**An example request call with the parameter:**
<details>
<summary>
An example request call with the parameter: - Details
</summary>

```json
{
    "jsonrpc": "2.0",
    "method": "PxStat.Data.Cube_API.ReadDataset",
    "params": {
        "matrix": "LRM14",
        "language": "en",
        "m2m": false
    },
    "id": "2"
}
```
</details>

**Return:** Metadata in JSON-stat format. (`json-stat` or `px` or `csv`)

</details>

<hr>

## Read Pre Dataset
<details>
<summary>
Read Pre Dataset- Details
</summary>

Reads any Dataset (including pre-release data) based on Release Code and other criteria. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Anonymous` 

**Privilege :** `N/A` 

**Method:** `PxStat.Data.Cube_API.ReadPreDataset`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|release|Int|null|Release Code|
|format|String|`json-stat*`|`json-stat` or `px` or `csv`|
|language|String|`en*`|LngIsoCode e.g. "en"|
|role|JSON-stat role|null|See JSON-stat documentation|
|dimension|JSON-stat dimension|null| See JSON-stat documentation|

*These defaults may vary depending on API configuration

**An example request call with the parameter:**
<details>
<summary>
An example request call with the parameter: - Details
</summary>

```json
{
    "jsonrpc": "2.0",
    "method": "PxStat.Data.Cube_API.ReadPreDataset",
    "params": {
        "release": "4",
        "language": "en",
        "format": "json-stat",
        "role": {
            "time": [
                "TLIST(M1)"
            ],
            "metric": [
                "Statistic"
            ]
        },
        "dimension": [
            {
                "id": "TLIST(M1)",
                "category": {
                    "index": [
                        "201403"
                    ]
                }
            },
            {
                "id": "C03056V03691",
                "category": {
                    "index": [
                        "03"
                    ]
                }
            }
        ],
        "m2m": false
    },
    "id": "2"
}
```

</details>

**Return:** `json-stat` or `px` or `csv` depending on the chosen `format` input parameter


</details>

<hr>

## Read Pre Metadata
<details>
<summary>
Read Pre Metadata - Details
</summary>



 Reads the metadata for a non live dataset based on Release code and other criteria. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.Cube_API.ReadPreMetadata`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|matrix | String| | Matrix code|
|format|String|`json-stat*`|`json-stat` or `px` or `csv`|
|release|Int|null|Release Number|
|language|String|`en*`|LngIsoCode e.g. "en"|
|role|JSON-stat role|null|See JSON-stat documentation|
|dimension|JSON-stat dimension|null| See JSON-stat documentation|
|m2m|boolean|true|m2m |

*This default may vary depending on API configuration

**An example request call with the parameter:**
<details>
<summary>
An example request call with the parameter: - Details
</summary>

```json
{
    "jsonrpc": "2.0",
    "method": "PxStat.Data.Cube_API.ReadDataset",
    "params": {
        "release": "2",
        "language": "en",
        "m2m": false
    },
    "id": "2"
}
```
</details>

**Return:** `json-stat` or `px` or `csv` depending on the chosen `format` input parameter

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>