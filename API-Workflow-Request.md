[Home](Home) / [API](API) / [Request](API-Workflow-Request)

### The API **Request** A Workflow Request is a user request to begin the workflow to create a live release. These APIs controls the Workflow Request process. Methods list with Parameters and Return examples.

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