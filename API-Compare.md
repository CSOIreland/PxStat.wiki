[Home](Home) / [API](API) / [Compare](API-Compare)

## ReadAmendment.

Reads data to the supplied Release Code. Data include "Corrected flag" ("status") for each record.

**Authentication:** `N/A` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.Compare_API.ReadAmendment`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release Code |
|LngIsoCode|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration.

**Return:** Data in `JSON-stat` format.

<hr>

## ReadAddition
.
Reads data to the supplied Release Code. Data include "Added flag" ("status") for each record.

**Authentication:** `N/A` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.Compare_API.ReadAddition`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release Code |
|LngIsoCode|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration.

**Return:**  Data in `JSON-stat` format.

<hr>

## ReadDeletion.

Reads data to the supplied Release Code. Data include "Deleted flag" ("status") for each record.

**Authentication:** `N/A` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.Compare_API.ReadDeletion`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release Code |
|LngIsoCode|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration.

**Return:**  Data in `JSON-stat` format.

<hr>

## ReadPreviousRelease.

Reads the Previous Release Code to the supplied Release code.

**Authentication:** `N/A` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.Compare_API.ReadPreviousRelease`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release Code |
|LngIsoCode|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration.

**Return:**  

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PreviousRlsCode` |String  | Code of the Previous Release Code |
