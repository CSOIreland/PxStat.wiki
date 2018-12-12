## Read
The Read method is used to return one or more Languages related to the Matrix. If a valid `LngIsoCode` is passed in, the method will return the corresponding language. If the default value for  `LngIsoCode` is passed in, the method will return all languages. 

**Authentication:** `Anonymous` 

**Privilege :** `None` 

**Method:** `PxStat.System.Settings.Language.Language_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| String | null | ISO 639-1: two-letter codes [ISO Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| String | ISO 639-1: two-letter codes [ISO Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) |
| `LngIsoName `| String  |ISO language name [ISO Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) |

## Create
 The Create method must receive ``LngIsoCode`` and ``LngIsoName`` as parameters. This has restricted access to Administrator or Power User only. If these are validated successfully, and the ``LngIsoCode`` doesn't already exist then this method will create the new entry.

**Authentication:** `Anonymous` 

**Privilege :** `None` 

**Method:** `PxStat.System.Settings.Language.Language_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| String | null | ISO 639-1: two-letter codes [ISO Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| String | ISO 639-1: two-letter codes [ISO Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) |
| `LngIsoName `| String  |ISO language name [ISO Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) |


## Update
Administrator or Power user only. Updates a language entity. Only the ``LngIsoName`` can be changed.

**Authentication:** `Anonymous` 

**Privilege :** `Power User` 

**Method:** `PxStat.System.Settings.Language.Language_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| String | null | ISO 639-1: two-letter codes [ISO Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| String | ISO 639-1: two-letter codes [ISO Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) |
| `LngIsoName `| String  |ISO language name [ISO Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) |

## Delete
 Administrator or Power user only. This method will delete an entity. A valid ``LngIsoCode`` must be supplied by the client.

**Authentication:** `Anonymous` 

**Privilege :** `Power User` 

**Method:** `PxStat.System.Settings.Language.Language_API.Delete.`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| String | null | ISO 639-1: two-letter codes [ISO Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| String | ISO 639-1: two-letter codes [ISO Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) |
| `LngIsoName `| String  |ISO language name [ISO Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) |


