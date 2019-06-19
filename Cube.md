## ReadCollection
Returns a Collection of JsonStat items. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Anonymous` 

**Privilege :** `N/A` 

**Method:** `PxStat.Data.Cube_API.ReadCollection`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`language`  | String  | null or empty |ISO Language code  |
|`dateFrom` | Date  ('YYYY-MM-DD')  | null or empty | Date from details |

**Return:** `json`
The json format follow the JSON-Stat schema. Please refer to JSON-stat documentation. An example (containing just one dataset) is shown below:
```json
{
    "jsonrpc": "2.0",
    "data": {
        "class": "collection",
        "link": {
            "item": [
                {
                    "class": "dataset",
                    "extension": {
                        "copyright": {
                            "label": "Central Statistics Office, Ireland",
                            "href": "https://www.cso.ie/en/inde.html"
                        },
                        "language": "ga"
                    },
                    "href": "https://data.cso.ie/data/SIA50",
                    "label": "Tréithe Déimeagrafacha Daoine Aonair (%)",
                    "updated": "2019-02-13T14:02:00.000Z"
                }
            ]
        },
        "version": "2.0"
    },
    "id": "2"
}
```

## ReadDataset
 Reads a live dataset based on specific criteria. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Anonymous` 

**Privilege :** `N/A` 

**Method:** `PxStat.Data.Cube_API.ReadDataset`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|matrix | String| | Matrix code|
|release|Int|null|Release code|
|language|String|`en*`|LngIsoCode e.g. "en"|
|format|String|`json-stat*`|`json-stat` or `px` or `csv`|
|role|JSON-stat role|null|See JSON-stat documentation|
|dimension|JSON-stat dimension|null| See JSON-stat documentation|
|m2m|boolean|true|m2m |

*These defaults may vary depending on API configuration

An example call is shown:
```json
{
    "jsonrpc": "2.0",
    "method" : "PxStat.Data.Cube_API.ReadDataset",
    "params" : {
  "matrix": "LRM07",
  "language": "en",
  "release":"1",
  "format": "json-stat",
  "role": {
    "time": [
      "Month"
    ],
    "metric": [
      "Statistic"
    ]
  },
  "dimension": []
}
    	,
    "id": "2"
}
```



**Return:** Statistical data in the chosen format (depends on the format chosen in the API call). 

## ReadMetadata
 Reads the metadata for a live dataset based on specific criteria. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Anonymous` 

**Privilege :** `N/A` 

**Method:** `PxStat.Data.Cube_API.ReadMetadata`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|matrix | String| | Matrix code|
|release|Int|null|Release number|
|format|String|`json-stat*`|`json-stat` or `px` or `csv`|
|language|String|`en*`|LngIsoCode e.g. "en"|
|role|JSON-stat role|null|See JSON-stat documentation|
|dimension|JSON-stat dimension|null| See JSON-stat documentation|
|m2m|boolean|true|m2m |

*This default may vary depending on API configuration

**Return:** Metadata in JSON-stat format. 

## ReadPreDataset
 Reads any Dataset (including pre-release data) based on Release Code and other criteria. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Anonymous` 

**Privilege :** `N/A` 

**Method:** `PxStat.Data.Cube_API.ReadPreDataset`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|release|Int|null|Release code|
|format|String|`json-stat*`|`json-stat` or `px` or `csv`|
|language|String|`en*`|LngIsoCode e.g. "en"|
|role|JSON-stat role|null|See JSON-stat documentation|
|dimension|JSON-stat dimension|null| See JSON-stat documentation|

*These defaults may vary depending on API configuration

**Return:** Statistical data in the chosen format (depends on the format chosen in the API call). 

## ReadPreMetadata
 Reads the metadata for a non live dataset based on Release code and other criteria. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.Cube_API.ReadPreMetadata`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|matrix | String| | Matrix code|
|format|String|`json-stat*`|`json-stat` or `px` or `csv`|
|release|Int|null|Release number|
|language|String|`en*`|LngIsoCode e.g. "en"|
|role|JSON-stat role|null|See JSON-stat documentation|
|dimension|JSON-stat dimension|null| See JSON-stat documentation|
|m2m|boolean|true|m2m |

*This default may vary depending on API configuration

**Return:** Metadata in the JSON-stat format.