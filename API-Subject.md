[Home](Home) / [API](API) / [Subject](API-Subject)

### The API **Subject** APIs to control creation, reading, updating and deleting of Subjects. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read - Details
</summary>

Reads a Subject. If the Subject Code `SbjCode` parameter is supplied then the Subject corresponding to that code will be returned. Otherwise all Subjects are returned.<p>
If the ISO Language Code `LngIsoCode` parameter is supplied then the API will return the Subject name in that Language provided a translation exists. If no translation exists then the Subject name will be returned in the default Language of the Subject.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Subject_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjCode` | Int| null | Subject Code|
|`LngIsoCode` | String | null | ISO Language Code|

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`SbjCode`  | Int|  |
|`SbjValue` | String  |  |
|`PrcCount` | Int | Count of Products attached to this Subject |

</details>

<hr>

## Create
<details>
<summary>
Create - Details
</summary>

Creates a new Subject. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Subject_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjValue` |String  |  | Subject Name |

**Return:** String with value of `success`

</details>

<hr>

## Update
<details>
<summary>
Update - Details
</summary>

Updates a Subject. If the ISO Language Code `LngIsoCode` parameter is supplied, and the Language is different to the default Language, we assume that this is a request to create a translation of the Subject name to the requested Language.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Subject_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjCode`  | Integer   |  | Subject Code |
|`SbjValue` | String    |  | Subject Value |
|`LngIsoCode` | String    | null | ISO Language Code |

**Return:** String with value of `success` 

</details>

<hr>

## Delete
<details>
<summary>
Delete - Details
</summary>

Deletes a Subject

**Authentication:**  `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Subject_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `SbjCode`| Integer |  | Subject Code |

**Return:** String with value of `success` 

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>
