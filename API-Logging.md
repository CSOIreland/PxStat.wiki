[Home](Home) / [API](API) / [Logging](API-Logging)

### The API **Logging** are used to read Application Logging's. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read - Details
</summary>

Reads logging entries. Logging entries level is defined by deployment environment (All – Log everything
Debug, Info, Warn, Error, Fatal, Off – Don’t log anything). You may get a list of current values by using the Read Type API (see below).

The `StartDate `and `EndDate` parameters should use the Sortable Date format, i.e. "yyyy-MM-ddTHH:mm:ss"

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`

**Method:** `Logging.Logging_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LggDatetimeStart`          | DateTime  |  |Start of Date/Time range for this read.|
|`LggDatetimeEnd`            | DateTime  |  |End of Date/Time range for this read|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`LggDatetime`|String|AD User Name of the account that logged in| 
|`LggThread`|String|Privilege of the account that logged in| 
|`LggClass`|String|IP address of the client| 
|`LggMethod`|String|Fully qualified name of the API that was called| 
|`LggLine` |String|Parameters supplied when calling the API| 
|`LggMessage` |String|User Agent string from the HTTP request object| 
|`LggException` |String|Date/Time of API Request | 

</details>

```json
[
    {
        "LggDatetime":"2019-07-18T10:00:21.65",
        "LggThread":"12","LggLevel":"INFO",
        "LggClass":"API.JSONRPC",
        "LggMethod":"ProcessRequest",
        "LggLine":"53",
        "LggMessage":"API Interface Opened",
        "LggException":""
    }
]

```


<hr>