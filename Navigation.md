## Read
<details>
<summary>
Read  - Details
</summary>

Reads a summary of Subjects and Products for navigation purposes. If the LngIsoCode parameter is sent then the API will return versions of Product name and Subject name in that language if such translations exist. Otherwise it returns the names in the default Language of the Product/Subject.

**Authentication:** `Anonymous` 

**Privilege :** `N/A`  

**Method:** `PxStat.System.Navigation.Navigation_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LngIsoCode`|String |null |ISO Language code |

**Return:** `Array` [ `Object` ]
<details>
<summary>
Return - Details
</summary>

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`SbjCode`  |Int |Subject code  |
|`SbjValue` |String|Subject name  |
|`product` |Array [Product] | A list of Products associated with this Subject |

_product_ <p>

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PrcCode`  |Int |Product code  |
|`PrcValue`  |String|Subject code  |
|`PrcReleaseCount`  |Int |Count of live Releases associated with this Product  |

</details>

</details>

<hr>

## Search
<details>
<summary>
Search - Details
</summary>

To use this API either the "Search" parameter or at least one of the other parameters (apart from LngIsoCode) must be sent.<p>
The LngIsoCode parameter tells the API which language is used to return the data. If there is a version of a Matrix in that language then the returned data will be in that Language. 

**Authentication:** `Anonymous` 

**Privilege :** `N/A`  

**Method:** `PxStat.System.Navigation.Subject_API.Read`

**Parameters:**
Note - The Boolean parameters can be considered to be nullable. A null value does not equate to "false", rather it indicates that this parameter will not form part of the search.

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LngIsoCode` |String |null |ISO Language code |
|`MtrCode` |String |null |Matrix code|
|`MtrOfficialFlag` |Boolean |null |Official Flag indicator |
|`SbjCode` |Int |0 |Subject code |
|`PrcCode` |Int |0 |Product code |
|`CprCode` |String |null |Copyright code |
|`RlsEmergencyFlag` |Boolean |null |Emergency Flag indicator |
|`RlsReservationFlag` |Boolean |null |Reservation Flag indicator |
|`RlsArchiveFlag` |Boolean |null |Archive Flag indicator |
|`RlsAnalyticalFlag` |Boolean |null |Analytical Flag indicator |
|`Search` |String |null |Search term  |

**Return:** `Array` [ `Object` ]
<details>
<summary>
Return - Details
</summary>


| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`MtrCode`  |String |Matrix code  |
|`MtrTitle` |String |Matrix title  |
|`MtrOfficialFlag` |Boolean |Official Flag indicator  |
|`SbjCode` |Int |Subject code  |
|`SbjValue` |String|Subject name  |
|`PrcCode` |Int |Product code  |
|`PrcValue` |String |Product value  |
|`RlsLiveDatetimeFrom` |DateTime |Start date of Release  |
|`RlsEmergencyFlag` |Boolean |Emergency flag indicator  |
|`RlsReservationFlag` |Boolean |Reservation flag indicator  |
|`RlsArchiveFlag` |Boolean |Archive flag indicator  |
|`RlsAnalyticalFlag` |Boolean |Analytical flag indicator  |
|`RlsDependencyFlag` |Boolean |Dependency flag indicator  |
|`CprCode` |String |Copyright code  |
|`CprValue` |String |Copyright value  |
|`LngIsoCode` |String |ISO Language code of the returned Matrix  |
|`LngIsoName` |String |Language Name of the returned Matrix  |
|`classification` |Array[Classification] |Array of Classifications  |
|`FrqCode` |String |Frequency code  |
|`FrqValue` |String |Frequency value  |
|`period` |Array[Period] |List of periods  |
|`Score` |Int |Relevance score for keyword searches* |
<p>
*Higher score indicates more relevance. A score of zero is returned for entity searches. It is expected that entity search results take precedence over keyword searches.
<p>

Classification <p>

| Name | Type | Description  |
| :--- | :--- | :--- | 
|`ClsCode` |String |Classification code |
|`ClsValue` |String |Classification value |
|`ClsGeoFlag` |String |Geo Flag - Indicates this is geographic data|
|`ClsGeoUrl` |String |Geo Url - The url of the Geo resource |

Period <p>

| Name | Type | Description  |
| :--- | :--- | :--- | 
|`PrdValue` |String | Product value |

</details>

</details>

<hr>