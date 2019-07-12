[Home](Home) / [API](API) / [Workflow Request](API-WorkflowRequest)

### The API **Workflow Request** Methods list with Parameters and Return examples.

## Create
<details>
<summary>
Create - Details
</summary>

Creates a Workflow Request 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Workflow.WorkflowRequest_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RqsCode |String|  | Request Code|
|CmmValue |String  |  | Request Comment|
|WrqDatetime |DateTime  | null for FLAG,ROLLBACK,DELETE | Requested Date Time of Release|
|RlsCode |Int  |  | Release Code|
|WrqEmergencyFlag |Boolean  | null for FLAG,ROLLBACK,DELETE |Flag to indicate Emergency Release |
|WrqReservationFlag | Boolean   | null for ROLLBACK,DELETE |Flag to indicate Reservation |
|WrqArchiveFlag |Boolean    | null for ROLLBACK,DELETE |Flag to indicate Archive |
|WrqAlertFlag | Boolean   | null ROLLBACK,DELETE | Flag to indicate Alert|
|CcnUsername |String  | System User  |System User |

**Return:** String with value of `success`

</details>

<hr>

## Delete
<details>
<summary>
Delete - Details
</summary>

Deletes a Workflow Request. This may only be done if the Workflow Request is in the Awaiting Response status. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.Workflow.WorkflowRequest_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |  | Release Code|
|CcnUsername |String  | System User  |System User |

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>