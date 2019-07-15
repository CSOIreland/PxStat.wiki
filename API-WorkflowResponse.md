[Home](Home) / [API](API) / [Workflow Response](API-WorkflowResponse)

### The API **Workflow Response** These APIs control access to the approval process for Workflow requests. Methods list with Parameters and Return examples.

## Create
<details>
<summary>
Create - Details
</summary>

Creates a Workflow Response 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.Workflow.WorkflowResponse_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| CmmValue|String  |  |Comment for the Workflow Response |
|RspCode |String  |  |Response Code |
|RlsCode | Int |  |Release Code |
|CcnUsername |String  | System User  |System User |

**Return:** String with value of `success`
</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>