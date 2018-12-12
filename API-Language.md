## Read
The Read method is used to return one or more Languages.This has a public anonymous access. If a valid ``Language ISO code`` is passed in, the method will attempt to read a corresponding entry from the database. If no ``Language ISO code`` is passed in, the method will return all languages. If no data found, a ``null is returned``.

**Authentication:** `Anonymous` 

**Privilege :** `None` 

**Method:** `PxStat.System.Settings.Language.Language_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| String | | Example: en |
| `LngIsoName `| String | | Example: English |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| String | Example: en |
| `LngIsoName `| String  |Example : English |

## Create
 The Create method must receive ``LngIsoCode`` and ``LngIsoName`` as parameters. This has restricted access to Administrator or Power User only. If these are validated successfully, and the ``LngIsoCode`` doesn't already exist then this method will create the new entry.

**Authentication:** `Anonymous` 

**Privilege :** `None` 

**Method:** `PxStat.System.Settings.Language.Language_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| string | | Example : en |
| `LngIsoName `| string | | Example: English |

**Return:** `Array` of `Object`

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| string | Example: en |
| `LngIsoName `| string | Example: English |


## Update
Administrator or Power user only. Updates a language entity. Only the ``LngIsoName`` can be changed.

**Authentication:** `Anonymous` 

**Privilege :** `Power User` 

**Method:** `PxStat.System.Settings.Language.Language_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| string | | Example : en |
| `LngIsoName `| string | | Example: English |

**Return:** `Array` of `Object`

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| string | | Example : en |
| `LngIsoName `| string | | Example: English |

## Delete
 Administrator or Power user only. This method will delete an entity. A valid ``LngIsoCode`` must be supplied by the client.

**Authentication:** `Anonymous` 

**Privilege :** `Power User` 

**Method:** `PxStat.System.Settings.Language.Language_API.Delete.`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| string | | Example : en |
| `LngIsoName `| string | | Example: English |

**Return:** `Array` of `Object`

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| string | | Example : en |
| `LngIsoName `| string | | Example: English |


