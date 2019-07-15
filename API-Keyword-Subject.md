[Home](Home) / [API](API) / [Keyword Subject](API-Keyword-Subject)

### The API **Keyword Subject** A Keyword Subject is a search keyword, related to an individual subject, that is used to enable searches. These APIs control the creation and reading of Keyword Subjects. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read - Details
</summary>

Reads a subject keyword. If no parameters are sent then all Keyword Subjects will be returned. If only Keyword Subject Code `KsbCode` is sent then that Keyword Subject will be returned. If only Subject Code `SbjCode` is sent then all Keyword Subjects for that Subject Code `SbjCode` will be returned.

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Keyword_Subject_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KsbCode` | Integer |  | Keyword Subject Code|
|`SbjCode` | Integer | 0 or empty | Subject Code|


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KsbCode` | Integer  | Keyword Subject Code |
|`KsbValue` | String| Keywrod Subject Value |
|`KsbMandatoryFlag` | Boolean| Indicates if the keyword is mandatory |
|`SbjCode` | Integer  | Subject Code |

</details>

<hr>

## Create
<details>
<summary>
Create - Details
</summary>

 Creates a non-mandatory Subject Keyword.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Keyword_Subject_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KsbValue` | String |  | Keyword Subject Value |
|`SbjCode`  | Integer|  | Subject Code |

**Return:** String with value of `success`

</details>

<hr>

## Update
<details>
<summary>
Update - Details
</summary>

Updates a subject keyword.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Keyword_Subject_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KsbValue`| String  |  | Keyword Subject Value |
|`KsbCode` | Integer |  | Subject Code |

**Return:** String with value of `success`

</details>

<hr>

## Delete
<details>
<summary>
Delete - Details
</summary>

Deletes a subject keyword. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Keyword_Subject_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `KsbCode`| Integer | | Keyword Subject Code|

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>