## Read
The Read method is used to return one or more Languages.This has a public anonymous access.If a valid ``Language ISO code`` is passed in, the method will attempt to read a corresponding entry from the database. If no ``Language ISO code`` is passed in, the method will return all languages. If no data found, a ``null is returned``.

**Authentication:** `Anonymous` 

**Privilege :** `None` 

**Method:** `PxStat.System.Settings.Language.Language_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| String | | Blah blah blah |
| `LngIsoName `| Integer | | Blah blah blah |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| String | Blah blah blah |
| `LngIsoName `| String  |Blah blah blah |

## Create
 The Create method must receive ``LngIsoCode`` and ``LngIsoName`` as parameters. This has restricted access to Administrator or Power User only. If these are validated successfully, and the ``LngIsoCode`` doesn't already exist then this method will create the new entry.

**Authentication:** `Anonymous` 

**Privilege :** `None` 

**Method:** `PxStat.System.Settings.Language.Language_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| string | | Blah blah blah |
| `LngIsoName `| string | | Blah blah blah |

**Return:** `Array` of `Object`

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| string | Blah blah blah |
| `LngIsoName `| string |Blah blah blah |


## Update
This method without any parameters will return the featured models from the front page of OurBricks. If the ``q`` parameter is given, it will instead search the database for the given query. This resource accepts only ``GET`` requests.

**Authentication:** `Anonymous` 

**Privilege :** `None` 

**Method:** `PxStat.System.Settings.Language_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `LngIsoCode `| string | | Blah blah blah |
| `LngIsoName `| string | | Blah blah blah |

**Return:** `Array` of `Object`

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `LngIsoCode `| string | Blah blah blah |
| `LngIsoName `| string |Blah blah blah |




