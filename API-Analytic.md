[Home](Home) / [API](API) / [Analytic](API-Analytic)

### Analytics provide data regarding web activity to the site. Methods list with Parameters and Return examples.

## Read

Read a summary of analytics

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.Security.Analytic_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DateFrom`          |Date ('YYYY-MM-DD')    |         | Start of the date range for Read                |
|`DateTo`            |Date ('YYYY-MM-DD')    |         | End of the date range for Read                  |
|`SbjCode`           |Integer  | 0       | Subject Code - optional                         |
|`PrcCode`           |Integer  | 0       | Product Code - optional                         |
|`NltInternalNetworkMask`   |Boolean  | false   | To exclude internal access events - optional    |
|`ExcludeInternal`   |Boolean  | false   | To exclude internal access events - optional       |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PublishDate`          | Date    | Start of the date range for Read                                  |
|`MtrCode`           |Integer  | Matrix Code                                                        |
|`MtrTitle`           |String| Matrix title|
|`PrcCode`           |Integer  | Product Code                                                        |
|`PrcValue`           |String| Product value                                                        |
|`SbjCode`           |Integer  | Subject Code                                          |
|`SbjValue`           |String| Subject Value                                                        |
|`NltBot`           |Integer  | Counts                                          |
|`NltM2m`           |Integer  | Counts                                           |
|`NltUser`  |Table    | Security_Analytic_InternalNetworks - User Defined Yype            |
|`Total`           |Integer  | Counts                                                                             |

<hr>

## ReadBrowser

Reads an analytic report based on Browser

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Analytic_API.ReadBrowser`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DateFrom`          |Date  ('YYYY-MM-DD')   |         | Start of the date range for Read                   |
|`DateTo`            |Date  ('YYYY-MM-DD')   |         | End of the date range for Read                     |
|`SbjCode`           |Integer  | 0       | Subject Code - optional                         |
|`PrcCode`           |Integer  | 0       | Product Code - optional                         |
|`NltInternalNetworkMask`   |Boolean  | false   | To exclude internal access events - optional    |
|`ExcludeInternal`   |Boolean  | false   | To exclude internal access events - optional       |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`DateFrom`          | Date    | Start of the date range for Read                                  |
|`DateTo`            |Date     | End of the date range for Read                                    |
|`MtrCode`           |Integer  | Matrix Code                                                        |
|`InternalNetworks`  |Table    | Security_Analytic_InternalNetworks - user defined type            |

<hr>

## ReadTimeLine

Reads an analytic report based on Dates

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Analytic_API.ReadTimeline`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DateFrom`          |Date ('YYYY-MM-DD')    |         | Start of the date range for Read               |
|`DateTo`            |Date ('YYYY-MM-DD')    |         | End of the date range for Read                 |
|`MtrCode`           |Integer  |         | Matrix Code - optional                         |
|`LngIsoCode`           |Integer  |         | Matrix Code - optional                         |
|`SbjCode`           |Integer  |         | Subject Code - optional                         |
|`PrcCode`           |Integer  |         | Product Code - optional                         |
|`ExcludeInternal`   |Boolean  | false   | To exclude internal access events - optional   |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`DateFrom`          | Date    | Start of the date range for Read                                  |
|`DateTo`            |Date     | End of the date range for Read                                    |
|`MtrCode`           |Integer  | Matrix Code                                                       |
|`InternalNetworks`  |Table    | Security_Analytic_InternalNetworks - user defined type            |

<hr>

## ReadOs

Read an analytic report based on Operating System

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Analytic_API.ReadOs`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DateFrom`          |Date  ('YYYY-MM-DD')   |         | Start of the date range for Read               |
|`DateTo`            |Date  ('YYYY-MM-DD')   |         | End of the date range for Read                 |
|`SbjCode`           |Integer  |         | Subject Code - optional                         |
|`PrcCode`           |Integer  |         | Product Code - optional                         |
|`MtrCode`           |Integer  |     null    | Matrix Code - optional                         |
|`NltInternalNetworkMask`   |Boolean  | false   | To exclude internal access events - optional    |
|`ExcludeInternal`   |Boolean  | false   | To exclude internal access events - optional   |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`DateFrom`          | Date    | Start of the date range for Read                                  |
|`DateTo`            |Date     | End of the date range for Read                                    |
|`MtrCode`           |Integer  | Matrix Code                                                       |
|`InternalNetworks`  |Table    | Security_Analytic_InternalNetworks - user defined type            |

<hr>

## ReadReferrer

Reads an analytic report based on Referrers

**Authentication:** `Windows` 

**Privilege :** `Administrator`  , `Power User`  

**Method:** `PxStat.Security.Analytic_API.ReadReferrer`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DateFrom`          |Date ('YYYY-MM-DD')    |         | Start of the date range for Read               |
|`DateTo`            |Date ('YYYY-MM-DD')    |         | End of the date range for Read                 |
|`SbjCode`           |Integer  |         | Subject Code - optional                         |
|`PrcCode`           |Integer  |         | Product Code - optional                         |
|`NltInternalNetworkMask`   |Boolean  | false   | To exclude internal access events - optional    |
|`MtrCode`           |Integer  |         | Matrix Code - optional                         |
|`ExcludeInternal`   |Boolean  | false   | To exclude internal access events - optional   |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`DateFrom`          | Date    | Start of the date range for Read                                  |
|`DateTo`            |Date     | End of the date range for Read                                    |
|`MtrCode`           |Integer  | Matrix Code                                                       |
|`InternalNetworks`  |Table    | Security_Analytic_InternalNetworks - user defined type            |

<hr>

## ReadLanguage

Reads an analytic report based on Language

**Authentication:** `Windows` 

**Privilege :** `Administrator`  , `Power User`  

**Method:** `PxStat.Security.Analytic_API.ReadLanguage`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DateFrom`          |Date ('YYYY-MM-DD')    |         | Start of the date range for Read               |
|`DateTo`            |Date ('YYYY-MM-DD')    |         | End of the date range for Read                 |
|`SbjCode`           |Integer  |         | Subject Code - optional                         |
|`PrcCode`           |Integer  |         | Product Code - optional                         |
|`NltInternalNetworkMask`   |Boolean  | false   | To exclude internal access events - optional    |
|`MtrCode`           |Integer  |         | Matrix Code - optional                         |
|`ExcludeInternal`   |Boolean  | false   | To exclude internal access events - optional   |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`DateFrom`          | Date    | Start of the date range for Read                                  |
|`DateTo`            |Date     | End of the date range for Read                                    |
|`MtrCode`           |Integer  | Matrix Code                                                       |
|`InternalNetworks`  |Table    | Security_Analytic_InternalNetworks - user defined type            |

