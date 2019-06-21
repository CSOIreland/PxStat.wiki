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
|`KsbCode` | Integer |  | KeywordSubject code|
|`SbjCode` | Integer | 0 or empty | Subject code|


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`KsbCode` | Integer  | KeywordSubject code |
|`KsbValue` | String| KeywrodSubject value |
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
|`KsbValue` | String |  | KeywordSubject value |
|`SbjCode`  | Integer|  | Subject code |

**Return:** String with value of `success` or error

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
|`KsbValue`| String  |  | KeywordSubject value |
|`KsbCode` | Integer |  | Subject code |

**Return:** String with value of `success` or error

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
| `KsbCode`| Integer | | KeywordSubject code|

**Return:** String with value of `success` or error

</details>

<hr>

