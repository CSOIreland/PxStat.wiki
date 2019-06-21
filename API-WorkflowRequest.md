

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
|RqsCode |String|  | Request code|
|CmmValue |String  |  | Request comment|
|WrqDatetime |DateTime  | null for FLAG,ROLLBACK,DELETE | Requested Datetime of Release|
|RlsCode |Int  |  | Release code|
|WrqEmergencyFlag |Boolean  | null for FLAG,ROLLBACK,DELETE |Flag to indicate Emergency Release |
|WrqReservationFlag | Boolean   | null for ROLLBACK,DELETE |Flag to indicate Reservation |
|WrqArchiveFlag |Boolean    | null for ROLLBACK,DELETE |Flag to indicate Archive |
|WrqAlertFlag | Boolean   | null ROLLBACK,DELETE | Flag to indicate Alert|
|CcnUsername |String  | System User  |System User |

**Return:** String with value of `success` or error

</details>

<hr>

## Delete
<details>
<summary>
Delete - Details
</summary>

Deletes a Workflow Request. This may only be done if the WorkflowRequest is in the AwaitingResponse status. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.Workflow.WorkflowRequest_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |  | Release code|
|CcnUsername |String  | System User  |System User |

**Return:** String with value of `success` or error

</details>

<hr>