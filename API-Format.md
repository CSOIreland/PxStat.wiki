[Home](Home) / [API](API) / [Format](API-Format)

### The API **Format** APIs to control  reading Formats. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read  - Details
</summary>

Reads a Format entry. If no parameters are sent then all Formats will be returned. Otherwise the API will return the Formats corresponding to the parameter(s) that are sent.

**Authentication:** `Anonymous` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Settings.Format_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`FrmType`    | String | null| File type of PX|
|`FrmVersion` | String | null | The version of the PX file e.g. '2013'|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`FrmType`    | String | File type of PX|
|`FrmVersion` | String | The version of the PX file e.g. '2013'|

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>