[Home](Home) / [API](API) / [Compare](API-Compare)

### The API **Compare** The Compare APIs allow similar releases to be compared and differences in the releases to be viewed. Methods list with Parameters and  Return examples.

## Read Amendment
<details>
<summary>
Read Amendment- Details
</summary>

Reads data to the supplied Release Code. Data include "Corrected flag" ("status") for each record.

**Authentication:** `N/A` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `Pxstat.Data.Compare_API.ReadAmendment`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release Code |
|language|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration

**Return:** Data in `JSON-stat` format.

</details>

<hr>

## Read Addition
<details>
<summary>
Read Addition- Details
</summary>

Reads data to the supplied Release Code. Data include "Added flag" ("status") for each record.

**Authentication:** `N/A` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `Pxstat.Data.Compare_API.ReadAddition`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release Code |
|language|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration

**Return:**  Data in `JSON-stat` format.

</details>

<hr>

## Read Deletion
<details>
<summary>
Read Deletion- Details
</summary>

Reads data to the supplied Release Code. Data include "Deleted flag" ("status") for each record.

**Authentication:** `N/A` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `Pxstat.Data.Compare_API.ReadDeletion`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release Code |
|language|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration

**Return:**  Data in `JSON-stat` format.

</details>

<hr>

## Read Previous Release
<details>
<summary>
Read Previous Release- Details
</summary>

Reads the Previous Release Code to the supplied Release code.

**Authentication:** `N/A` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `Pxstat.Data.Compare_API.ReadPreviousRelease`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release Code |
|language|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration

**Return:**  

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PreviousRlsCode` |String  | Code of the Previous Release Code |

</details>

<hr>

<p align="right">
<a href="#read-amendment">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>