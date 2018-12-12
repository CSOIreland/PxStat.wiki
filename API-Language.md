## Read
The Read method is used to return one or more Languages.This has a public anonymous access.If a valid ``Language ISO code`` is passed in, the method will attempt to read a corresponding entry from the database. If no ``Language ISO code`` is passed in, the method will return all languages. If no data found, a ``null is returned``.

**Authentication:** `Anonymous` 

**Privilege :** `None` 

**Method:** `PxStat.System.Settings.Language_API.Read`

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
This method without any parameters will return the featured models from the front page of OurBricks. If the ``q`` parameter is given, it will instead search the database for the given query. This resource accepts only ``GET`` requests.

**Authentication:** `Anonymous` 

**Privilege :** `None` 

**Method:** `PxStat.System.Settings.Language_API.Create`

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




