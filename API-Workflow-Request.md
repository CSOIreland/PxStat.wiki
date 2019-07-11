[Home](Home) / [API](API) / [Request](API-Workflow-Request)

### The API **Request** Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read - Details

</details>
Reads the list of Request entities

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `PowerUser` 

**Method:** `PxStat.Workflow.Request_API.Read`

**Parameters:**

|Name | Type | Default | Description  |
|:--- | :--- | :--- | :--- | 
|RlsCode | Integer| null| The Release Code |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|RqsCode | String | Request Code |
|RqsValue | String | Request Value|
|RlsCode | Integer| Release Code |

</summary>

<hr>

<p align="right">
<a href="#">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>