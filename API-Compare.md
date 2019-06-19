## Read Amendment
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
|Return: Metadata in JSON-stat format. |

## Read Addition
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
|Return: Metadata in JSON-stat format. |




## Read Deletion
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
|Return: Metadata in JSON-stat format.|


## Read Previous Release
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
