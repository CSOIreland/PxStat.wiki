

## Create
Creates a Workflow Request 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Workflow.WorkflowRequest_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RqsCode |String|  | Request code|
|CmmValue |String  |  | Request comment|
|WrqDatetime |DateTime  |  | Requested Datetime of Release|
|RlsCode |Int  |  | Release code|
|WrqEmergencyFlag |Boolean  |  |Flag to indicate Emergency Release |
|WrqReservationFlag | Boolean   |  |Flag to indicate Reservation |
|WrqArchiveFlag |Boolean    |  |Flag to indicate Archive |
|WrqAlertFlag | Boolean   |  | Flag to indicate Alert|

**Return:** `success` `error`



## Delete
Deletes a Workflow Request. This may only be done if the WorkflowRequest is in the AwaitingResponse status. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.Workflow.WorkflowRequest_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |  | Release code|

**Return:** `success` `error`