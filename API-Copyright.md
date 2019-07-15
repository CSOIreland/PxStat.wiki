[Home](Home) / [API](API) / [Copyright](API-Copyright)

### The API **Copyright** APIs to control creating, deleting, updating and reading Copyrights. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read  - Details
</summary>

Reads Copyright.

**Authentication:** `Anonymous` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.System.Settings.Copyright_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CprCode` | String | 0 or empty| A code to describe the copyright owner of the statistical data |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`CprCode`  | String  | A code to describe the Copyright owner of the statistical data  |
|`CprValue` | String  | The name of the Copyright entity  |
|`CprUrl`   | String  | The Url address of the Copyright entity |
|`RlsCount`   | Int| The number of Releases using this Copyright |

</details>

<hr>

## Create
<details>
<summary>
Create - Details
</summary>

Creates a new Copyright
 
**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Settings.Copyright_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CprCode`  | String |  | A code to describe the Copyright owner of the statistical data  |
|`CprValue` | String |  | The name of the Copyright entity  |
|`CprUrl`   | String |  | The Url address of the Copyright entity |

**Return:** String with value of `success`

</details>

<hr>

## Update
<details>
<summary>
Update - Details
</summary>

Updates an existing copyright


**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Settings.Copyright_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CprCodeOld` | String  |  | The original code to describe the Copyright owner of the statistical data  |
|`CprCodeNew` | String  |  | The updated code to describe the Copyright owner of the statistical data |
|`CprValue`   | String  |  | The name of the Copyright entity |
|`CprUrl`     | String  |  | The Url address of the Copyright entity  |

**Return:** String with value of `success`

</details>

<hr>

## Delete
<details>
<summary>
Delete - Details
</summary>

Deletes a Copyright

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`   

**Method:** `PxStat.System.Settings.Copyright_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `CprCode`| String |  | A code to describe the Copyright owner of the statistical data  |

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>