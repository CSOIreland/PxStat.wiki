## Create
Creates a skeleton px file (no time values, no data) based on the supplied parameters

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Build.PxFileBuild_API.Create`

**Parameters:** Array (Json)

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| ``|  |  | |

**Return:** `Array` [ `` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|``         |  |  |  
```json
{`
    `"MtrCode": "DX13",`
    `"MtrOfficialFlag": true,`
    `"LngIsoCode": "en",`
    `"format": "px",`
    `"Dimension": [`
        `{`
            `"LngIsoCode": "en",`
            `"MtrTitle": "MatrixTitle",`
            `"FrqCode": "TLIST(A1)",`
            `"FrqValue": "MatrixFrequencyValue",`
            `"MtrNote": "MatrixNote",`
            `"CprValue": "Central Statistics Office, Ireland",`
            `"Classification": [`
                `{`
                    `"ClsCode": "ClassificationsDX13Code",`
                    `"ClsValue": "ClassificationsDX13Value",`
                    `"ClsGeoUrl": "",`
                    `"Variable": [`
                        `{`
                            `"VrbCode": "01",`
                            `"VrbValue": "State"`
                        `},`
                        `{`
                            `"VrbCode": "02",`
                            `"VrbValue": "Dublin"`
                        `},`
                        `{`
                            `"VrbCode": "03",`
                            `"VrbValue": "Cork"`
                        `}`
                    `]`
                `}`
            `],`
            `"Statistic": [`
                `{`
                    `"SttCode": "0001",`
                    `"SttValue": "Number of persons",`
                    `"SttUnit": "Number",`
                    `"SttDecimal": "1"`
                `},`
                `{`
                    `"SttCode": "0002",`
                    `"SttValue": "Percentage of persons",`
                    `"SttUnit": "%",`
                    `"SttDecimal": "6"`
                `},`
                `{`
                    `"SttCode": "0003",`
                    `"SttValue": "Percentage of area",`
                    `"SttUnit": "%",`
                    `"SttDecimal": "4"`
                `}`
            `],`
            `"StatisticLabel": "MatrixTitle"`
        `}`
    `]`
`}`
```