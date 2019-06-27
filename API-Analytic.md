API's to read analytics. All API's take a parameter of ExcludeInternal (true/false). If this parameter is asserted, it means that the requester wishes to exclude certain IP addresses from the calculations. A comma separated list of such IP addresses is held in the API config file.


## Read
<details>
<summary>
Read - Details
</summary>

Read a summary of analytics

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.Security.Analytic_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DateFrom`          |Date ('YYYY-MM-DD')    |         | Start of the date range for Read                |
|`DateTo`            |Date ('YYYY-MM-DD')    |         | End of the date range for Read                  |
|`SbjCode`           |Integer  | 0       | Subject code - optional                         |
|`PrcCode`           |Integer  | 0       | Product code - optional                         |
|`NltInternalNetworkMask`   |Boolean  | false   | To exclude internal access events - optional    |
|`ExcludeInternal`   |Boolean  | false   | To exclude internal access events - optional       |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PublishDate`          | Date    | Start of the date range for Read                                  |
|`MtrCode`           |Integer  | Matrix code                                                        |
|`MtrTitle`           |String| Matrix title|
|`PrcCode`           |Integer  | Product code                                                        |
|`PrcValue`           |String| Product value                                                        |
|`SbjCode`           |Integer  | Subject code                                          |
|`SbjValue`           |String| Subject value                                                        |
|`NltBot`           |Integer  | counts                                          |
|`NltM2m`           |Integer  | counts                                           |
|`NltUser`  |Table    | Security_Analytic_InternalNetworks - user defined type            |
|`Total`           |Integer  | counts                                                                             |

</details>

<hr>

## Read Browser
<details>
<summary>
Read Browser - Details
</summary>

Reads an analytic report based on Browser

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Analytic_API.ReadBrowser`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DateFrom`          |Date  ('YYYY-MM-DD')   |         | Start of the date range for Read                   |
|`DateTo`            |Date  ('YYYY-MM-DD')   |         | End of the date range for Read                     |
|`SbjCode`           |Integer  | 0       | Subject code - optional                         |
|`PrcCode`           |Integer  | 0       | Product code - optional                         |
|`NltInternalNetworkMask`   |Boolean  | false   | To exclude internal access events - optional    |
|`ExcludeInternal`   |Boolean  | false   | To exclude internal access events - optional       |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`DateFrom`          | Date    | Start of the date range for Read                                  |
|`DateTo`            |Date     | End of the date range for Read                                    |
|`MtrCode`           |Integer  | Matrix code                                                        |
|`InternalNetworks`  |Table    | Security_Analytic_InternalNetworks - user defined type            |

</details>

<hr>

## Read Time Line
<details>
<summary>
Read Time Line - Details
</summary>

Reads an analytic report based on Dates

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Analytic_API.ReadTimeline`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DateFrom`          |Date ('YYYY-MM-DD')    |         | Start of the date range for Read               |
|`DateTo`            |Date ('YYYY-MM-DD')    |         | End of the date range for Read                 |
|`MtrCode`           |Integer  |         | Matrix code - optional                         |
|`LngIsoCode`           |Integer  |         | Matrix code - optional                         |
|`SbjCode`           |Integer  |         | Subject code - optional                         |
|`PrcCode`           |Integer  |         | Product code - optional                         |
|`ExcludeInternal`   |Boolean  | false   | To exclude internal access events - optional   |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`DateFrom`          | Date    | Start of the date range for Read                                  |
|`DateTo`            |Date     | End of the date range for Read                                    |
|`MtrCode`           |Integer  | Matrix code                                                       |
|`InternalNetworks`  |Table    | Security_Analytic_InternalNetworks - user defined type            |

</details>

<hr>

## Read Os
<details>
<summary>
Read Os - Details
</summary>

Read an analytic report based on Operating System

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Security.Analytic_API.ReadOs`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DateFrom`          |Date  ('YYYY-MM-DD')   |         | Start of the date range for Read               |
|`DateTo`            |Date  ('YYYY-MM-DD')   |         | End of the date range for Read                 |
|`SbjCode`           |Integer  |         | Subject code - optional                         |
|`PrcCode`           |Integer  |         | Product code - optional                         |
|`MtrCode`           |Integer  |     null    | Matrix code - optional                         |
|`NltInternalNetworkMask`   |Boolean  | false   | To exclude internal access events - optional    |
|`ExcludeInternal`   |Boolean  | false   | To exclude internal access events - optional   |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`DateFrom`          | Date    | Start of the date range for Read                                  |
|`DateTo`            |Date     | End of the date range for Read                                    |
|`MtrCode`           |Integer  | Matrix code                                                       |
|`InternalNetworks`  |Table    | Security_Analytic_InternalNetworks - user defined type            |

</details>

<hr>

## Read Referrer
<details>
<summary>
Read Referrer - Details
</summary>

Reads an analytic report based on Referrers

**Authentication:** `Windows` 

**Privilege :** `Administrator`  , `Power User`  

**Method:** `PxStat.Security.Analytic_API.ReadReferrer`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`DateFrom`          |Date ('YYYY-MM-DD')    |         | Start of the date range for Read               |
|`DateTo`            |Date ('YYYY-MM-DD')    |         | End of the date range for Read                 |
|`SbjCode`           |Integer  |         | Subject code - optional                         |
|`PrcCode`           |Integer  |         | Product code - optional                         |
|`NltInternalNetworkMask`   |Boolean  | false   | To exclude internal access events - optional    |
|`MtrCode`           |Integer  |         | Matrix code - optional                         |
|`ExcludeInternal`   |Boolean  | false   | To exclude internal access events - optional   |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`DateFrom`          | Date    | Start of the date range for Read                                  |
|`DateTo`            |Date     | End of the date range for Read                                    |
|`MtrCode`           |Integer  | Matrix code                                                       |
|`InternalNetworks`  |Table    | Security_Analytic_InternalNetworks - user defined type            |

</details>

<hr>

<p align="right">
<a href="#read">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>

