## Read
Gets details of a Workflow Request and corresponding Response and Signoff. The WrqCurrentFlagOnly parameter is used to indicate whether or not we only want to read the current Workflow Request. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Workflow.Workflow_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |0 or empty  |Release code |
|WrqCurrentFlagOnly|Boolean|true |Flag to indicate if we only want to view current Workflow Requests|

**Return:** `Array` `Workflow` 

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|RlsCode | Int | Release code  |
|WrqDatetime | Datetime | Time and Date of scheduled release |
|WrqEmergencyFlag | Boolean | Emergency flag indicator |
|WrqReservationFlag | Boolean | Reservation flag indicator |
|WrqArchiveFlag | Boolean | Archive flag indicator |
|WrqAlertFlag | Boolean | Alert flag indicator |
|RqsCode | String | Workflow Request code, e.g. one of "PUBLISH","FLAG","ROLLBACK","DELETE" |
|RqsValue | String | Description of the Workflow Request type  |
|RqsCmmValue | String | Comment for the Workflow Request  |
|RqsCcnCreateUsername | String | AD username of the account that created the Workflow Request |
|RqsDtgCreateDatetime | Datetime | Time and Date of Workflow Request creation |
|RspCode | String | Workflow Response code, e.g. one of "APPROVED","REJECTED" |
|RspValue | String | Description of Workflow Response |
|RspCmmValue | String | Comment for Workflow Response |
|RspCcnCreateUsername | String | AD username of the account the created the Workflow Response |
|RspDtgCreateDatetime | Datetime | Time and Date of Workflow Response creation |
|SgnCode | String |  Workflow Signoff code, e.g. one of "APPROVED","REJECTED" |
|SgnValue | String | Description of the Workflow Signoff|
|SgnCmmValue | String | Comment for the Workflow Signoff|
|SgnCcnCreateUsername | String | AD username of the account the created the Workflow Signoff|
|SgnDtgCreateDatetime | Datetime | Time and Date of Workflow Signoff creation |

## Read All
Gets details of a Workflow Request and corresponding Response and Signoff. The WrqCurrentFlagOnly parameter is used to indicate whether or not we only want to read the current Workflow Request. 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Workflow.Workflow_API.ReadAll`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |0 or empty  |Release code |
|CcnUsername |Int  | String  |System User |

**Return:** `Array` `Workflow` 
TO check !!!!
| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|RlsCode | Int | Release code  |
|WrqDatetime | Datetime | Time and Date of scheduled release |
|WrqEmergencyFlag | Boolean | Emergency flag indicator |
|WrqReservationFlag | Boolean | Reservation flag indicator |
|WrqArchiveFlag | Boolean | Archive flag indicator |
|WrqAlertFlag | Boolean | Alert flag indicator |
|RqsCode | String | Workflow Request code, e.g. one of "PUBLISH","FLAG","ROLLBACK","DELETE" |
|RqsValue | String | Description of the Workflow Request type  |
|RqsCmmValue | String | Comment for the Workflow Request  |
|RqsCcnCreateUsername | String | AD username of the account that created the Workflow Request |
|RqsDtgCreateDatetime | Datetime | Time and Date of Workflow Request creation |
|RspCode | String | Workflow Response code, e.g. one of "APPROVED","REJECTED" |
|RspValue | String | Description of Workflow Response |
|RspCmmValue | String | Comment for Workflow Response |
|RspCcnCreateUsername | String | AD username of the account the created the Workflow Response |
|RspDtgCreateDatetime | Datetime | Time and Date of Workflow Response creation |
|SgnCode | String |  Workflow Signoff code, e.g. one of "APPROVED","REJECTED" |
|SgnValue | String | Description of the Workflow Signoff|
|SgnCmmValue | String | Comment for the Workflow Signoff|
|SgnCcnCreateUsername | String | AD username of the account the created the Workflow Signoff|
|SgnDtgCreateDatetime | Datetime | Time and Date of Workflow Signoff creation |

## ReadAwaitingSignoff
Reads a list of Workflows that are in a state of Awaiting Signoff

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `PowerUser`

**Method:** `PxStat.Workflow.Workflow_API.ReadAwaitingSignoff`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |0 or empty  |Release code |
|CcnUsername |Int  | String  |System User |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`RlsCode` | Int | Release code |
|`MtrCode` | String | Matrix code |
|`GrpCode` | String | Code of the Group to which the Release is assigned |
|`GrpName` | String | Name of the Group to which the Release is assigned |
|`RqsCode` | String |  Workflow Request code, e.g. one of "PUBLISH","FLAG","ROLLBACK","DELETE" |
|`RqsValue` | String | Description of the Workflow Request type |
|`CmmRequestValue` | String | Comment for the Workflow Request |
|`CmmResponseValue` | String |Comment for the Workflow Response  |


## ReadAwaitingResponse
Reads a list of Workflows that are in a state of Awaiting Response

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `PowerUser`

**Method:** `PxStat.Workflow.Workflow_API.ReadAwaitingResponse`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |0 or empty  |Release code |
|CcnUsername |String   | System User |System User |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`RlsCode` | Int | Release code |
|`MtrCode` | String | Matrix code |
|`GrpCode` | String | Code of the Group to which the Release is assigned |
|`GrpName` | String | Name of the Group to which the Release is assigned |
|`RqsCode` | String |  Workflow Request code, e.g. one of "PUBLISH","FLAG","ROLLBACK","DELETE" |
|`RqsValue` | String | Description of the Workflow Request type |
|`CmmRequestValue` | String | Comment for the Workflow Request |


## ReadWorkInProgress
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
|`RlsCode` | Int | Release code |
|`MtrCode` | String | Matrix code |
|`GrpCode` | String | Code of the Group to which the Release is assigned |
|`GrpName` | String | Name of the Group to which the Release is assigned |

## ReadHistory
Reads a Workflow History

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Workflow.Workflow_API.ReadHistory`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode |Int  |0 or empty  |Release code |
|CcnUsername |String  | System User |System User |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| `RlsCode`| Int| |
|`RqsCode` | String |  Workflow Request code, e.g. one of "PUBLISH","FLAG","ROLLBACK","DELETE" |
|`RqsValue` | String | Description of the Workflow Request type |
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

## Delete
 Entry point to the API method - Deletes a Copyright

**Authentication:** `` 

**Privilege :** `` 

**Method:** ``

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| ``|  | | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
| ``| String | |
| ``| String | |



