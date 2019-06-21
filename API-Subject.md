## Read
<details>
<summary>
Read - Details
</summary>

Reads a Subject. If the SbjCode parameter is supplied then the Subject corresponding to that code will be returned. Otherwise all Subjects are returned.<p>
If the LngIsoCode parameter is supplied then the API will return the Subject name in that Language provided a translation exists. If no translation exists then the Subject name will be returned in the default Language of the Subject.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Subject_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjCode` | Int| null | Subject code|
|`LngIsoCode` | String | null | ISO Language code|

**Return:** `Array` [ `Subject` ]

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
|`SbjValue` |String  |  | Subject name |

**Return:** `success` or `error` 

</details>

<hr>

## Update
<details>
<summary>
Create - Details
</summary>

Updates a Subject. If the LngIsoCode parameter is supplied, and the Language is different to the default Language, we assume that this is a request to create a translation of the Subject name to the requested Language.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Subject_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`SbjCode`  | Integer   |  | Subject code |
|`SbjValue` | String    |  | Subject value |
|`LngIsoCode` | String    | null | ISO Language code |

**Return:** `success` or `error` 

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
| `SbjCode`| Integer |  | Subject code |

**Return:** `success` or `error` 

</details>

<hr>