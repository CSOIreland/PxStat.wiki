[Home](Home) / [API](API) / [Analytic](API-Analytic)

### Analytics provide data regarding web activity to the site. API's to read analytics. All API's take a parameter of ExcludeInternal (true/false). If this parameter is asserted, it means that the requester wishes to exclude certain IP addresses from the calculations. A comma separated list of such IP addresses is held in the API config file.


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

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>

