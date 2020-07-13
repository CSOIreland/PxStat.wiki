[Home](Home) / [API](API) / [Cube `PxAPIv1`](API-Cube-PxAPIv1)

## Summary
The PxAPIvi interface uses a REST-like endpoint to return data and metadata. The following data/metadata may be returned by the interface:
* Available Subjects
* Available Products for a Subject
* Current data tables for a Product
* Metadata for a table
* Data for a table. This will require a query object being passed, either as a Query Definition (i.e. in the url of a GET request) or in the Request Body (in the case of a POST request). The query will filter the data to be returned.

## Request url

The format of the Request url is as follows:

**/pxapiv1/language/[subject]/[product]/[table]/?[query definition]**

Optional parameters are shown in square brackets, however if an optional parameter is included then all of the preceding parameters must be included as well. The number of parameters included will define the nature of the returned data.

## Read Subjects
The call shown below will return a list of valid live Subjects:

**/pxapiv1/language/**

The "language" parameter in this case represents the user's preferred language. If the data is available in that language, the output will be in that language. If not, then the data will be delivered in the default language of the system.

The language parameter must conform to the ISO 639-1 code, e.g. English="en", Irish="ga", Swedish="sv" etc.

Output example for /pxapiv1/en/:
```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "SbjCode": 11,
            "SbjValue": "Business Expenditure on Research and Development",
            "PrcCount": 1
        },
        {
            "SbjCode": 4,
            "SbjValue": "Census 2016",
            "PrcCount": 4
        }
}
```

**Subject:**

| Name | Type | Description  |
| :--- | :--- | :--- | 
|`SbjCode`  | Int|Subject Identifier  |
|`SbjValue` |String |  Name of the subject |
|`PrcCount` |Int|  Number of Products associated with this Subject |

## Read Products
The call shown below will return a list of valid live Products for a given Subject:

**/pxapiv1/language/subject**
Output example for /pxapiv1/en/4:
```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "PrcCode": "C2016P3",
            "PrcValue": "Profile 3 - An Age Profile of Ireland",
            "SbjCode": 4,
            "SbjValue": "Census 2016",
            "PrcReleaseCount": 29
        },
        {
            "PrcCode": "CODE2",
            "PrcValue": "Profile 1 - Housing in Ireland",
            "SbjCode": 4,
            "SbjValue": "Census 2016",
            "PrcReleaseCount": 2
        },
        {
            "PrcCode": "CODE3",
            "PrcValue": "Profile 1 - Housing in Ireland",
            "SbjCode": 4,
            "SbjValue": "Census 2016",
            "PrcReleaseCount": 0
        }
}
```
**Product:**

| Name | Type | Description  |
| :--- | :--- | :--- | 
|`PrcCode`  | String|Product Identifier  |
|`PrcValue` |String |  Name of the Product|
|`SbjCode`  | Int|Subject Identifier  |
|`SbjValue` |String |  Name of the subject |
|`PrcReleaseCount` |Int| Count of live tables associated with this Product|

## Read Collection for Product
The call shown below will return a list of live tables for a given Product. The data is formatted as a JSON-stat Collection object. For details of the Collection object, see https://json-stat.org/format/schema/2.0/collection.json


**/pxapiv1/language/subject/product**
Output example for /pxapiv1/en/4/C2016P3
```json
{
    "jsonrpc": "2.0",
    "result": {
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
                        "C02": {
                            "category": {},
                            "label": "Age of youngest child"
                        },
                        "C01": {
                            "category": {},
                            "label": "Electoral Division"
                        }
                    },
                    "extension": {
                        "copyright": {
                            "name": "Central Statistics Office, Ireland",
                            "code": "CSO",
                            "href": "https://www.cso.ie"
                        },
                        "exceptional": true,
                        "language": {
                            "code": "en",
                            "name": "English"
                        },
                        "matrix": "SAPTHM4TBL4"
                    },
                    "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/SAPTHM4TBL4/JSON-stat/2.0/en",
                    "id": [
                        "TLIST(A1)"
                    ],
                    "label": "Families by age of youngest child",
                    "link": {
                        "alternate": [
                            {
                                "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/SAPTHM4TBL4/CSV/1.0/en"
                            },
                            {
                                "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/SAPTHM4TBL4/JSON-stat/1.0/en"
                            },
                            {
                                "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/SAPTHM4TBL4/PX/2013/en"
                            },
                            {
                                "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/SAPTHM4TBL4/XLSX/2007/en"
                            }
                        ]
                    },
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
                                    "2016",
                                    "2011"
                                ],
                                "label": {
                                    "2016": "2016",
                                    "2011": "2011"
                                }
                            },
                            "label": "Census year"
                        },
                        "C01": {
                            "category": {},
                            "label": "Electoral Division"
                        },
                        "C02": {
                            "category": {},
                            "label": "Number of children born"
                        }
                    },
                    "extension": {
                        "copyright": {
                            "name": "Central Statistics Office, Ireland",
                            "code": "CSO",
                            "href": "https://www.cso.ie"
                        },
                        "exceptional": true,
                        "language": {
                            "code": "en",
                            "name": "English"
                        },
                        "matrix": "SAPTHM4TBL6"
                    },
                    "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/SAPTHM4TBL6/JSON-stat/1.0/en",
                    "id": [
                        "TLIST(A1)"
                    ],
                    "label": "Females aged 20 years or over by number of children born",
                    "link": {
                        "alternate": [
                            {
                                "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/SAPTHM4TBL6/CSV/1.0/en"
                            },
                            {
                                "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/SAPTHM4TBL6/PX/2013/en"
                            },
                            {
                                "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/SAPTHM4TBL6/XLSX/2007/en"
                            },
                            {
                                "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/SAPTHM4TBL6/JSON-stat/2.0/en"
                            }
                        ]
                    },
                    "role": {
                        "metric": [
                            "STATISTIC"
                        ],
                        "time": [
                            "TLIST(A1)"
                        ]
                    },
                    "size": [],
                    "updated": "2020-01-23T9:36:48.480Z"
                }
             }
         }
    }
}
```

## Read Metadata of a Table 
The call shown below will return the metadata for a table The data is formatted as a JSON-stat object. This is equivalent to a standard JSON-stat object except without the data.


**/pxapiv1/language/subject/product/table**

Output example for /pxapiv1/en/4/C2016P3/TSA02
```json

{
    "jsonrpc": "2.0",
    "result": {
        "class": "dataset",
        "dimension": {
            "STATISTIC": {
                "category": {
                    "index": [
                        "TSA02C1",
                        "TSA02C2",
                        "TSA02C3"
                    ],
                    "label": {
                        "TSA02C1": "Trade Price Index for Imports (Base 2010=100)",
                        "TSA02C2": "Trade Price Index for Exports (Base 2010=100)",
                        "TSA02C3": "Terms of Trade Index (Base 2010=100)"
                    },
                    "unit": {
                        "TSA02C1": {
                            "decimals": 1,
                            "label": "Base 2010=100",
                            "position": "end"
                        },
                        "TSA02C2": {
                            "decimals": 1,
                            "label": "Base 2010=100",
                            "position": "end"
                        },
                        "TSA02C3": {
                            "decimals": 1,
                            "label": "Base 2010=100",
                            "position": "end"
                        }
                    }
                },
                "label": "Statistic"
            },
            "TLIST(A1)": {
                "category": {
                    "index": [
                        "2016",
                        "2017",
                        "2018",
                        "2019"
                    ],
                    "label": {
                        "2016": "2016",
                        "2017": "2017",
                        "2018": "2018",
                        "2019": "2019"
                    }
                },
                "label": "Year"
            },
            "AASTATE": {
                "category": {
                    "index": [
                        "-"
                    ],
                    "label": {
                        "-": "State"
                    }
                },
                "label": "State"
            }
        },
        "extension": {
            "matrix": "TSA02",
            "reasons": [],
            "language": {
                "code": "en",
                "name": "English"
            },
            "contact": {
                "name": "John Carroll",
                "email": "john.carroll@cso.ie",
                "phone": ""
            },
            "subject": {
                "code": 11,
                "value": "Business Expenditure on Research and Development"
            },
            "product": {
                "code": "BERD",
                "value": "BERD Region"
            },
            "official": true,
            "copyright": {
                "name": "Central Statistics Office, Ireland",
                "code": "CSO",
                "href": "https://www.cso.ie"
            },
            "exceptional": true,
            "reservation": false,
            "archive": false,
            "analytical": false,
            "dependency": false
        },
        "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/TSA02/JSON-stat/2.0/en",
        "id": [
            "STATISTIC",
            "TLIST(A1)",
            "AASTATE"
        ],
        "label": "Merchandise Trade Price Indices",
        "link": {
            "alternate": [
                {
                    "type": "text/csv",
                    "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/TSA02/CSV/1.0/en"
                },
                {
                    "type": "application/json",
                    "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/TSA02/JSON-stat/1.0/en"
                },
                {
                    "type": "text/plain",
                    "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/TSA02/PX/2013/en"
                },
                {
                    "type": "application/base64",
                    "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/TSA02/XLSX/2007/en"
                }
            ]
        },
        "note": [],
        "role": {
            "metric": [
                "STATISTIC"
            ],
            "time": [
                "TLIST(A1)"
            ]
        },
        "size": [
            3,
            4,
            1
        ],
        "updated": "2020-07-08T11:51:48.437Z",
        "version": "2.0"
    },
    "id": null
}
```

## Read Table Data 
The call shown below will return the data for a table. The query object enables us to filter the data by any combination of dimension value or values.
The query will exist either as a Query Definition at the end of the url (e.g. a GET request) or in the Request Body (e.g. a POST request).

For details of the Query object, please see [Data Formats](Data-Formats)

GET Request
**/pxapiv1/language/subject/product/table?query={query}**

An example of a query included in the Query Definition is:


					/pxapiv1/en/4/C2016P3/TSA02/?query={"class": "query",
					"id": [
						"STATISTIC",
						"TLIST(A1)"
					],
					"dimension": {
						"STATISTIC": {
							"category": {
								"index": [
									"TSA02C3"
								]
							}
						},
						"TLIST(A1)": {
							"category": {
								"index": [
									"2019",
									"2018"
								]
							}
						}
					},
					"extension": {
						"language": {
							"code": "en"
						},
						"format": {
							"type": "JSON-stat",
							"version": "2.0"
						},
						"matrix": "TSA02"
					},
					"version": "2.0"
				}
			}
                  }
        
Alternatively, we can make the call as /pxapiv1/en/4/C2016P3/TSA02/ while including the query in the body of the Request.

In the example below, we want to filter as follows:
* Only data for STATISTIC with code TSA02C3 (1 item)
* Only data for TLIST(A1) with codes 2018 and 2019 (2 items)
* Looking at the metadata tells us there's another dimen sion called AASTATE. However, as we want all values of AASTATE, we do not include a filter for this dimension. There is 1 item in this dimension

The total number of datapoints returned will be 1 x 2 x 1, i.e. 2 datapoints. The ordering is per the metadata, i.e. STATISTIC, TLIST(A1), AASTATE.

A JSON-stat object is returned, see below:
```json
{
    "jsonrpc": "2.0",
    "result": {
        "class": "dataset",
        "dimension": {
            "STATISTIC": {
                "category": {
                    "index": [
                        "TSA02C3"
                    ],
                    "label": {
                        "TSA02C3": "Terms of Trade Index (Base 2010=100)"
                    },
                    "unit": {
                        "TSA02C3": {
                            "decimals": 1,
                            "label": "Base 2010=100",
                            "position": "end"
                        }
                    }
                },
                "label": "Statistic"
            },
            "TLIST(A1)": {
                "category": {
                    "index": [
                        "2018",
                        "2019"
                    ],
                    "label": {
                        "2018": "2018",
                        "2019": "2019"
                    }
                },
                "label": "Year"
            },
            "AASTATE": {
                "category": {
                    "index": [
                        "-"
                    ],
                    "label": {
                        "-": "State"
                    }
                },
                "label": "State"
            }
        },
        "extension": {
            "matrix": "TSA02",
            "reasons": [],
            "language": {
                "code": "en",
                "name": "English"
            },
            "contact": {
                "name": "John Carroll",
                "email": "john.carroll@cso.ie",
                "phone": ""
            },
            "subject": {
                "code": 11,
                "value": "Business Expenditure on Research and Development"
            },
            "product": {
                "code": "BERD",
                "value": "BERD Region"
            },
            "official": true,
            "copyright": {
                "name": "Central Statistics Office, Ireland",
                "code": "CSO",
                "href": "https://www.cso.ie"
            },
            "exceptional": true,
            "reservation": false,
            "archive": false,
            "analytical": false,
            "dependency": false
        },
        "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/TSA02/JSON-stat/2.0/en",
        "id": [
            "STATISTIC",
            "TLIST(A1)",
            "AASTATE"
        ],
        "label": "Merchandise Trade Price Indices",
        "link": {
            "alternate": [
                {
                    "type": "text/csv",
                    "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/TSA02/CSV/1.0/en"
                },
                {
                    "type": "application/json",
                    "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/TSA02/JSON-stat/1.0/en"
                },
                {
                    "type": "text/plain",
                    "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/TSA02/PX/2013/en"
                },
                {
                    "type": "application/base64",
                    "href": "https://dev-ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/TSA02/XLSX/2007/en"
                }
            ]
        },
        "note": [],
        "role": {
            "metric": [
                "STATISTIC"
            ],
            "time": [
                "TLIST(A1)"
            ]
        },
        "size": [
            1,
            2,
            1
        ],
        "updated": "2020-07-08T11:51:48.437Z",
        "value": [
            99.6,
            103.0
        ],
        "version": "2.0"
    },
    "id": null
}
```

## Logging

The following data is retained by the system as part of the API read process:

* All HTTP logs
* IP address of caller
* Parameters of the call
* Data for analysis, e.g. browser type, operating system etc
* Date and time

