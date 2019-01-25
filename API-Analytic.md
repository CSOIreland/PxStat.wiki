API's to read analytics. All API's take a parameter of ExcludeInternal (true/false). If this parameter is asserted, it means that the requester wishes to exclude certain IP addresses from the calculations. A comma separated list of such IP addresses is held in the API config file.


## Read
Read a summary of analytics

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator` 

**Method:** `PxStat.Security.Analytic_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DateFrom`          |Date     |         | Start of the date range for Read     |
|`DateTo`            |Date     |         | End of the date range for Read       |
|`SbjCode`           |Integer  | 0       | Subject code - optional              |
|`PrcCode`           |Integer  | 0       | Product code - optional              |
|`ExcludeInternal`   |Boolean  | false   | To exclude internal access events   |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`DateFrom`  | Date  | Start of the date range for Read  |
|`DateTo`            |Date     | End of the date range for Read                                    |
|`SbjCode`           |Integer  | Subject code - optional                                           |
|`PrcCode`           |Integer  | Product code - optional                                           |
|`InternalNetworks`  |Table    | Security_Analytic_InternalNetworks - user defined type            |
