

## Create
Creates a Workflow Publish.

   Rules for Workflow Publish:
     
     The actions will depend on (a) the Request type and (b) the current status of the Release
     
     Request type PUBLISH
     - Release must be Work In Progress (WIP)
     - The Create action sets the DatetimeFrom of the release to the WorkflowRequest Datetime
     - Updates the Emergency flag, Reservation flag, Archive flag, Alert flag values of the 
	 release to the corresponding values of the Workflow Request 
     - If there is a previous release for that Matrix Code, it sets the DatetimeTo to the 
	 WorkflowRequest Datetime
     
     Request type FLAG
     - Release must either be LiveNow or LiveNext
     - The create action updates the Emergency flag, Reservation flag, Archive flag and Alert flag values of the release to the corresponding values of the Workflow Request
     
     Request type DELETE (not to be confused with Rollback - see below)
     - Release must either be LiveNow or LiveNext or WIP
     - If the requested release is LiveNext, the API sets the corresponding LiveNow release 
	 DatetimeTo to NOW. Then soft delete the LiveNext release.
     - Alternatively, if the requested release is LiveNow, it sets the corresponding 
	 LiveNow release DatetimeTo to NOW.
     - Alternatively, if the requested release is WIP, it deletes the WIP release.
     - If the request release is any other status, output an error.
     
     Request type ROLLBACK
     - Release must either be LiveNow or LiveNext
     - If the requested release is LiveNext, the API deletes the LiveNext release. 
	 Then set the corresponding LiveNow release DatetimeTo to null
     - If the requested release is LiveNow, it finds the LivePrevious and deletes 
	 the LiveNow release. Then it sets the DatetimeTo of LivePrevious to null. 
     - If no LivePrevious is found then return an error.
     - If the request release is any other status, output an error.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Workflow.WorkflowPublish_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode | Int |  | Release code|
|PblCode | String |  | Publish code|
|CmmValue | String |  | Comment for Publish|

**Return:** `success` or `error`


