[Home](Home) / [API](API) / [Logging](API-Logging)

### The API **Logging** The trace APIs are used to read Application Loggings. Methods list with Parameters and Return examples.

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
|`TrcCcnUsername`|String|AD User Name of the account that logged in| 
|`TrcPrvValue`|String|Privilege of the account that logged in| 
|`TrcIp`|String|IP address of the client| 
|`TrcMethod`|String|Fully qualified name of the API that was called| 
|`TrcParams` |String|Parameters supplied when calling the API| 
|`TrcUserAgent` |String|User Agent string from the HTTP request object| 
|`TrcDateTime` |String|Date/Time of API Request | 

</details>

<hr>