## Read
Reads a Format entry

**Authentication:** `Anonymous` 

**Privilege :** `Admin` `PowerUser` 

**Method:** `PxStat.System.Settings.Format_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`FrmType`    | String | PX   | File type of PX|
|`FrmVersion` | String | null | The version of the PX file e.g. '2013'|

**Return:** `Array` [ `Copyright` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`FrmType`    | String | File type of PX|
|`FrmVersion` | String | The version of the PX file e.g. '2013'|



