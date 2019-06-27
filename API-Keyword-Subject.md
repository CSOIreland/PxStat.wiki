## Read
<details>
<summary>
Read - Details
</summary>

Reads a subject keyword. If no parameters are sent then all KeywordSubjects will be returned. If only KsbCode is sent then that KeywordSubject will be returned. If only SbjCode is sent then all KeywordSubjects for that SbjCode will be returned.

**Authentication:** `Windows` 

**Privilege :** `PowerUser` 

**Method:** `PxStat.System.Navigation.Keyword_Subject_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`KsbCode` | Integer |  | Keyword Subject code|
|`SbjCode` | Integer | 0 or empty | Subject code|


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KsbCode` | Integer  | Keyword Subject code |
|`KsbValue` | String| Keywrod Subject value |
|`KsbMandatoryFlag` | Boolean| Indicates if the keyword is mandatory |
|`SbjCode` | Integer  | Subject code |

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
|`KsbValue` | String |  | Keyword Subject value |
|`SbjCode`  | Integer|  | Subject code |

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
|`KsbValue`| String  |  | Keyword Subject value |
|`KsbCode` | Integer |  | Subject code |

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
| `KsbCode`| Integer | | Keyword Subject code|

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#read">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>