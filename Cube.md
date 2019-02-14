## ReadCollection
Returns a Collection of JsonStat items. Please refer to JSON-stat documentation for a full explanation of the structure: https://json-stat.org/format/

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator`

**Method:** `PxStat.Data.Cube_API.ReadCollection`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`language` | String  | null or empty |ISO Language code |

**Return:** JSON-stat structure. Please refer to JSON-stat documentation. An example is shown below:

{<p>
    "jsonrpc": "2.0",<p>
    "data": {<p>
        "class": "collection",<p>
        "link": {<p>
            "item": [<p>
                {<p>
                    "class": "dataset",<p>
                    "extension": {<p>
                        "copyright": {<p>
                            "label": "Central Statistics Office, Ireland",<p>
                            "href": "https://www.cso.ie/en/inde.html"<p>
                        },<p>
                        "language": "ga"<p>
                    },
                    "href": "https://data.cso.ie/data/SIA50",<p>
                    "label": "Tréithe Déimeagrafacha Daoine Aonair (%)",<p>
                    "updated": "2019-02-13T14:02:00.000Z"<p>
                }<p>
            ]<p>
        },<p>
        "version": "2.0"<p>
    },<p>
    "id": "2"<p>
}<p>



