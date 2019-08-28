[Home](Home) / [API](API) / [Workflow Response](API-WorkflowResponse)

### The API **Workflow Response** These APIs control access to the approval process for Workflow requests. Methods list with Parameters and Return examples.

## Create

Creates a Workflow Response. On Approval, a Notification is sent to the Group  of the release and all Power Users. On Rejection, a Notification is sent to the Group of the release.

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
