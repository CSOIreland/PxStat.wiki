

## Create
Creates a Workflow Publish.

   Rules for Workflow Publish:
     
     The actions will depend on (a) the Request type and (b) the current status of the Release
     
     Request type PUBLISH
     - Release must be Work In Progress (WIP)
     - Set the DatetimeFrom of the release to the WorkflowRequest Datetime
     - Update the Emergency flag, Reservation flag, Archive flag, Alert flag values of the 
	 release to the corresponding values of the Workflow Request 
     - If there is a previous release for that Matrix Code, set the DatetimeTo to the 
	 WorkflowRequest Datetime
     
     Request type FLAG
     - Release must either be LiveNow or LiveNext
     - Update the Emergency flag, Reservation flag, Archive flag, Alert flag values 
	 of the release to the corresponding values of the Workflow Request
     
     Request type DELETE (not to be confused with Rollback - see below)
     - Release must either be LiveNow or LiveNext or WIP
     - If the requested release is LiveNext, set the corresponding LiveNow release 
	 DatetimeTo to NOW. Then soft delete the LiveNext release.
     - Alternatively, if the requested release is LiveNow, set the corresponding 
	 LiveNow release DatetimeTo to NOW.
     - Alternatively, if the requested release is WIP, soft delete the WIP release.
     - If the request release is any other status, output an error.
     
     Request type ROLLBACK
     - Release must either be LiveNow or LiveNext
     - If the requested release is LiveNext, soft delete the LiveNext release. 
	 Then set the corresponding LiveNow release DatetimeTo to null
     - If the requested release is LiveNow, find the LivePrevious and soft delete 
	 the LiveNow release. Then set the DatetimeTo of LivePrevious to null. 
     - If no LivePrevious is found then return an error.
     - If the request release is any other status, output an error.

**Authentication:** `Windows` 

**Privilege :** `Admin` `PowerUser` 

**Method:** `PxStat.Workflow.WorkflowPublish_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode | Int |  | Release code|
|PblCode | String |  | Publish code|
|CmmValue | String |  | Comment for Publish|

**Return:** `success` or `error`

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`` |  |  |
|`` |  |  |
|`` |  |  |
|`` |  |  |

