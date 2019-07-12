[Home](Home) / [API](API) / [Workflow](API-Workflow)

### The API **Workflow** Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read  - Details
</summary>

Gets details of a Workflow Request and corresponding Response and Signoff. The Current Workflow Requests `WrqCurrentFlagOnly `parameter is used to indicate whether or not we only want to read the current Workflow Request. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Workflow.Workflow_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |0 or empty  |Release Code |
|WrqCurrentFlagOnly|Boolean|true |Flag to indicate if we only want to view Current Workflow Requests|

**Return:** `Array` [`Object`]
<details>
<summary>
Object - Details
</summary>


| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|RlsCode | Int | Release Code  |
|WrqDatetime | Datetime | Time and Date of scheduled release |
|WrqEmergencyFlag | Boolean | Emergency flag indicator |
|WrqReservationFlag | Boolean | Reservation flag indicator |
|WrqArchiveFlag | Boolean | Archive flag indicator |
|WrqAlertFlag | Boolean | Alert flag indicator |
|RqsCode | String | Workflow Request Code, e.g. one of "PUBLISH","FLAG","ROLLBACK","DELETE" |
|RqsValue | String | Description of the Workflow Request type  |
|RqsCmmValue | String | Comment for the Workflow Request  |
|RqsCcnCreateUsername | String | AD username of the account that created the Workflow Request |
|RqsDtgCreateDatetime | Datetime | Time and Date of Workflow Request creation |
|RspCode | String | Workflow Response Code, e.g. one of "APPROVED","REJECTED" |
|RspValue | String | Description of Workflow Response |
|RspCmmValue | String | Comment for Workflow Response |
|RspCcnCreateUsername | String | AD username of the account the created the Workflow Response |
|RspDtgCreateDatetime | Datetime | Time and Date of Workflow Response creation |
|SgnCode | String |  Workflow Signoff Code, e.g. one of "APPROVED","REJECTED" |
|SgnValue | String | Description of the Workflow Signoff|
|SgnCmmValue | String | Comment for the Workflow Signoff|
|SgnCcnCreateUsername | String | AD username of the account the created the Workflow Signoff|
|SgnDtgCreateDatetime | Datetime | Time and Date of Workflow Signoff creation |

</details>

</details>

<hr>

## Read Awaiting Sign off
<details>
<summary>
Read Awaiting Sign off - Details
</summary>

Reads a list of Workflows that are in a state of Awaiting Signoff

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `PowerUser`

**Method:** `PxStat.Workflow.Workflow_API.ReadAwaitingSignoff`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |0 or empty  |Release Code |
|CcnUsername |String  | System User  |System User |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`RlsCode` | Int | Release Code |
|`MtrCode` | String | Matrix Code |
|`GrpCode` | String | Code of the Group to which the Release is assigned |
|`GrpName` | String | Name of the Group to which the Release is assigned |
|`RqsCode` | String |  Workflow Request Code, e.g. one of "PUBLISH","FLAG","ROLLBACK","DELETE" |
|`RqsValue` | String | Description of the Workflow Request Yype |
|`CmmRequestValue` | String | Comment for the Workflow Request |
|`CmmResponseValue` | String | Comment for the Workflow Response  |

</details>

<hr>

## Read Awaiting Response
<details>
<summary>
Read Awaiting Response - Details
</summary>

Reads a list of Workflows that are in a state of Awaiting Response

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `PowerUser`

**Method:** `PxStat.Workflow.Workflow_API.ReadAwaitingResponse`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |0 or empty  |Release Code |
|CcnUsername |String   | System User |System User |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`RlsCode` | Int | Release Code |
|`MtrCode` | String | Matrix Code |
|`GrpCode` | String | Code of the Group to which the Release is assigned |
|`GrpName` | String | Name of the Group to which the Release is assigned |
|`RqsCode` | String |  Workflow Request Code, e.g. one of "PUBLISH","FLAG","ROLLBACK","DELETE" |
|`RqsValue` | String | Description of the Workflow Request Type |
|`CmmRequestValue` | String | Comment for the Workflow Request |

</details>

<hr>

## Read Work In Progress
<details>
<summary>
Read Work In Progress - Details
</summary>

Reads a list of Workflows that are in a state of Work In Progress

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `PowerUser`

**Method:** `PxStat.Workflow.Workflow_API.WorkInProgress`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |0 or empty  |Release code |
|CcnUsername |String  | System User |System User |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`RlsCode` | Int | Release Code |
|`MtrCode` | String | Matrix Code |
|`GrpCode` | String | Code of the Group to which the Release is assigned |
|`GrpName` | String | Name of the Group to which the Release is assigned |

</details>

<hr>

## Read History
<details>
<summary>
Read History - Details
</summary>

Reads a Workflow History

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Workflow.Workflow_API.ReadHistory`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |0 or empty  |Release Code |
|CcnUsername |String  | System User |System User |

**Return:** `Array` [ `Object` ]
<details>
<summary>
Object - Details
</summary>


| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `RlsCode`| Int| |
|`RqsCode` | String |  Workflow Request code, e.g. one of "PUBLISH","FLAG","ROLLBACK","DELETE" |
|`RqsValue` | String | Description of the Workflow Request Type |
| `WrqCmmValue`| String | Comment for the Workflow Request |
| `WrqDateTime`| Datetime|Time and Date of scheduled release |
| `WrqEmergencyFlag`| Boolean|Emergency flag indicator |
| `WrqReservationFlag`| Boolean|Reservation flag indicator |
| `WrqAlertFlag`| Boolean|Alert flag indicator |
| `WrqArchiveFlag`| Boolean|Archive flag indicator |
| `WrqDtgCreateCcnUsername`| String | AD username of the account that created the Workflow Request|
| `WrqDtgCreateDateTime`| Datetime|Time and Date of Workflow Request creation |
| `RspCode`| String | Workflow Response code, e.g. one of "APPROVED","REJECTED"|
| `RspValue`| String | Description of Workflow Response|
| `WrsCmmValue`| String |Comment for Workflow Response |
| `WrsDtgCreateCcnUsername`| String |AD username of the account that created the Workflow Response|
| `WrsDtgCreateDateTime`| Datetime|Time and Date of Workflow Response creation |
| `SgnCode`| String |Workflow Signoff code, e.g. one of "APPROVED","REJECTED" |
| `SgnValue`| String |Description of the Workflow Signoff|
| `SgnCmmValue`| String |Comment for Workflow Signoff|
| `SgnDtgCreateCcnUsername`| String |AD username of the account that created the Signoff|
| `SgnDtgCreateDateTime`| Datetime| Time and Date of Workflow Signoff creation|

</details>

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>