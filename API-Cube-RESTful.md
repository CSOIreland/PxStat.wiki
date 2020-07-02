[Home](Home) / [API](API) / [Cube `RESTful`](API-Cube-RESTful)


This page contains the JSON-RPC versions of the Cube methods. For the JSON-RPC methods, please go to the [JSON-RPC page](API-Cube-PxAPIv1) for Cube.

## ReadCollection

Returns a Collection of JsonStat items. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Anonymous` 

**Privilege :** `N/A` 

**Method:** `PxStat.Data.Cube_API.ReadCollection/{datefrom}/{language}`

**Parameters:**
* datefrom - The start date for any items in the collection. If not supplied, all live datasets are returned.
* language - The preferred language of the metadata. If metadata is not found in this language, the metadata for the default language is returned. If no language is supplied, the default language is assumed.

**Return:** `json`

The Json format follow the JSON-Stat schema. Please refer to JSON-stat documentation. An example (containing just one dataset) is shown below:

```json
{
    "jsonrpc": "2.0",
    "data": {
        "class": "collection",
        "link": {
            "item": [
                {
                    "dimension": {
                        "STATISTIC": {
                            "category": {},
                            "label": "STATISTIC"
                        },
                        "TLIST(A1)": {
                            "category": {
                                "index": [
                                    "2011",
                                    "2016"
                                ],
                                "label": {
                                    "2011": "2011",
                                    "2016": "2016"
                                }
                            },
                            "label": "Census Year"
                        },
                        "C01": {
                            "category": {},
                            "label": "Electoral Division"
                        },
                        "C02": {
                            "category": {},
                            "label": "Age of youngest child"
                        }
                    },
                    "extension": {
                        "copyright": {
                            "name": "Central Statistics Office, Ireland",
                            "code": "CSO",
                            "href": "https://www.cso.ie"
                        },
                        "emergency": true,
                        "language": {
                            "code": "en",
                            "name": "English"
                        },
                        "matrix": "SAPTHM4TBL4"
                    },
                    "href": "https://dev-data.cso.ie/table/SAPTHM4TBL4",
                    "id": [
                        "TLIST(A1)"
                    ],
                    "label": "Families by age of youngest child",
                    "role": {
                        "metric": [
                            "STATISTIC"
                        ],
                        "time": [
                            "TLIST(A1)"
                        ]
                    },
                    "size": [],
                    "updated": "2020-01-22T14:54:39.680Z"
                },
                {
                    "dimension": {
                        "STATISTIC": {
                            "category": {},
                            "label": "STATISTIC"
                        },
                        "TLIST(A1)": {
                            "category": {
                                "index": [
                                    
                                    "2015",
                                    "2016",
                                    "2017",
                                    "2018"
                                ],
                                "label": {
                                    
                                    "2015": "2015",
                                    "2016": "2016",
                                    "2017": "2017",
                                    "2018": "2018"
                                }
                            },
                            "label": "Year"
                        },
                        "C02196V02652": {
                            "category": {},
                            "label": "State"
                        }
                    },
                    "extension": {
                        "copyright": {
                            "name": "Central Statistics Office, Ireland",
                            "code": "CSO",
                            "href": "https://www.cso.ie"
                        },
                        "emergency": true,
                        "language": {
                            "code": "en",
                            "name": "English"
                        },
                        "matrix": "CPA05"
                    },
                    "href": "https://dev-data.cso.ie/table/CPA05",
                    "id": [
                        "TLIST(A1)"
                    ],
                    "label": "Purchasing Power",
                    "role": {
                        "metric": [
                            "STATISTIC"
                        ],
                        "time": [
                            "TLIST(A1)"
                        ]
                    },
                    "size": [],
                    "updated": "2020-01-22T16:28:38.937Z"
                }
            ]
        },
        "version": "2.0"
    },
    "id": "2"
}
```
<hr>

## ReadDataset

Reads a live dataset based on specific criteria. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Anonymous` 

**Privilege :** `N/A` 

**Method:** `PxStat.Data.Cube_API.ReadDataset/[matrix]/[format_type]/[format_version]/{language}`

**Parameters:**
* matrix - The matrix code of the requested dataset
* format_type - The format type, i.e. one of PX,JSON-stat, CSV, XLSX
* format_version - The version of the format_type
* language - If no language is supplied, the default language is assumed.


<hr>
**Return:** Data in format: `JSON-stat` or `PX` or `csv` or `xlsx` depending on the chosen `format` input parameter

## ReadMetadata

Reads the metadata for a live dataset based on specific criteria. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Anonymous` 

**Privilege :** `N/A` 

**Method:** `PxStat.Data.Cube_API.ReadMetadata/[matrix]/{language}`

**Parameters:**
* matrix - The matrix code of the requested dataset
* format_type - The format type, i.e. one of PX,JSON-stat, CSV, XLSX
* format_version - The version of the format_type
* language - If no language is supplied, the default language is assumed.

}
```

**Return:** Metadata in JSON-stat format.

<hr>
