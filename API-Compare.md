## Read Amendment
Reads the Previous live Release to the supplied Release code. The view is restricted based on User Group membership.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `Pxstat.Data.Compare_API.ReadAmendment`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`RlsCode` | Integer  |  |Release code |
|language|String|`en*`|LngIsoCode e.g. "en"|

*This default may vary depending on API configuration

**Return:**  `Release` 

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`PreviousRlsCode` |String  | Code of the Previous Release Code |