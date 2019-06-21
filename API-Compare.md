## Read Amendment
<details>
<summary>
Read Amendment- Details
</summary>

Reads data to the supplied Release code. Data include "Corrected flag" ("status") for each record.

**Authentication:** `N/A` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `Pxstat.Data.Compare_API.ReadAmendment`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release code |
|language|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration

**Return:**  

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|Data in JSON-stat format. |

</details>

<hr>

## Read Addition
<details>
<summary>
Read Addition- Details
</summary>

Reads data to the supplied Release code. Data include "Added flag" ("status") for each record.

**Authentication:** `N/A` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `Pxstat.Data.Compare_API.ReadAddition`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release code |
|language|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration

**Return:**  

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|Data in JSON-stat format. |

</details>

<hr>

## Read Deletion
<details>
<summary>
Read Deletion- Details
</summary>

Reads data to the supplied Release code. Data include "Deleted flag" ("status") for each record.

**Authentication:** `N/A` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `Pxstat.Data.Compare_API.ReadDeletion`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release code |
|language|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration

**Return:**  

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|Data in JSON-stat format.|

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
|`RlsCode` | Integer  |  |Release code |
|language|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration

**Return:**  

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PreviousRlsCode` |String  | Code of the Previous Release Code |

</details>

<hr>