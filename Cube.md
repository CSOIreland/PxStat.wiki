## ReadCollection
Returns a Collection of JsonStat items. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Windows` 

**Privilege :** `All`

**Method:** `PxStat.Data.Cube_API.ReadCollection`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`language` | String  | null or empty |ISO Language code |

**Return:** JSON-stat structure. Please refer to JSON-stat documentation. An example (containing just one dataset) is shown below:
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
 Reads a dataset based on specific criteria. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator`

**Method:** `PxStat.Data.Cube_API.ReadCollection`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|matrix | matrix | | Matrix code|
|release|release|null|Release number|
|language|language||LngIsoCode e.g. "en"|
|format|format||`json-stat` or `px` or `csv`|
|role|JSON-stat role|null||
|dimension|JSON-stat dimension|null||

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
  "dimension": [],
  "m2m": false
}
    	,
    "id": "2"
} ```


**Return:** Statistical data in the chosen format (depends on the format chosen in the API call). Please refer to JSON-stat documentation for the JSON-stat example. An example in each format is shown below:

**json-stat:**
```json
{
    "jsonrpc": "2.0",
    "data": {
        "class": "dataset",
        "dimension": {
            "Statistic": {
                "category": {
                    "index": [
                        "0"
                    ],
                    "label": {
                        "0": "Persons on Live Register (Number)"
                    },
                    "unit": {
                        "0": {
                            "decimals": 0,
                            "label": "Number",
                            "position": "end"
                        }
                    }
                },
                "label": "Statistic"
            },
            "Month": {
                "category": {
                    "index": [
                        "2018M10",
                        "2018M11",
                        "2018M12"
                    ],
                    "label": {
                        "2018M10": "2018M10",
                        "2018M11": "2018M11",
                        "2018M12": "2018M12"
                    }
                },
                "label": "Month"
            },
            "Social Welfare Office": {
                "category": {
                    "index": [
                        "-"
                    ],
                    "label": {
                        "-": "State"
                    }
                },
                "label": "Social Welfare Office"
            },
            "Sex": {
                "category": {
                    "index": [
                        "-",
                        "1",
                        "2"
                    ],
                    "label": {
                        "1": "Male",
                        "2": "Female",
                        "-": "Both sexes"
                    }
                },
                "label": "Sex"
            },
            "Age Group": {
                "category": {
                    "index": [
                        "405",
                        "430",
                        "-"
                    ],
                    "label": {
                        "405": "Under 25 years",
                        "430": "25 years and over",
                        "-": "All ages"
                    }
                },
                "label": "Age Group"
            }
        },
        "extension": {
            "matrix": "LRM07",
            "releaseNote": "Release commend test Release commend test\n\n\n\nRelease commend test\n\n[i][b]Release commend test \"&pound;$%\"&pound;$%n 2345\"&pound;$%\"&pound;$%[/b][/i]\n\n[i][b]FGH4^&pound;$%^$%^%$^98974345[/b][/i]",
            "reasons": [
                "Reasons ext dsc"
            ],
            "language": "en",
            "contact": {
                "name": "asdfasdf",
                "email": "sdfsdf@com.ie",
                "phone": "(+253) 21 452 225"
            },
            "copyright": {
                "label": "Central Statistics Office, Ireland",
                "href": "https://www.cso.ie/en/inde.html"
            }
        },
        "id": [
            "Statistic",
            "Month",
            "Social Welfare Office",
            "Sex",
            "Age Group"
        ],
        "label": "Persons on Live Register (Number)",
        "note": [],
        "role": {
            "metric": [
                "Statistic"
            ],
            "time": [
                "Month"
            ]
        },
        "size": [
            1,
            3,
            1,
            3,
            3
        ],
        "updated": "2019-01-28T11:01:00.000Z",
        "value": [
            "21055",
            "178192",
            "199247",
            "12392",
            "100005",
            "112397",
            "8663",
            "78187",
            "86850",
            "20012",
            "176249",
            "196261",
            "11832",
            "99004",
            "110836",
            "8180",
            "77245",
            "85425",
            "19921",
            "179748",
            "199669",
            "11798",
            "100616",
            "112414",
            "8123",
            "79132",
            "87255"
        ],
        "version": "2.0"
    },
    "id": "2"
} ```



