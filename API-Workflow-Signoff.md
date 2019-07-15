[Home](Home) / [API](API) / [Workflow Signoff](API-Workflow-Signoff)

### The API **Workflow Signoff** These APIs control access to the Workflow-Signoff process (i.e. the final stage of a Workflow). Methods list with Parameters and Return examples.

## Create
<details>
<summary>
Create - Details
</summary>

Creates a Workflow Signoff.

   Rules for Workflow Signoff:
     
     The actions will depend on (a) the Request type and (b) the current status of the Release
     
     Request type PUBLISH
     - Release must be Work In Progress (WIP)
     - The Create action sets the Date time From of the release to the Workflow Request Date time
     - Updates the Emergency flag, Reservation flag, Archive flag, Alert flag values of the 
	 release to the corresponding values of the Workflow Request 
     - If there is a previous release for that Matrix Code, it sets the Date time To to the 
	 Workflow Request Date time
     - There must be a live Product associated with the Release before it can be published

     
     Request type FLAG
     - Release must either be Live Now or Live Next
     - The create action updates the Emergency flag, Reservation flag, Archive flag and Alert flag values of the release to the corresponding values of the Workflow Request
     
     Request type DELETE (not to be confused with Rollback - see below)
     - Release must either be Live Now or Live Next or WIP
     - If the requested release is Live Next, the API sets the corresponding Live Now release 
	 Date time To to NOW. Then soft delete the Live Next release.
     - Alternatively, if the requested release is Live Now, it sets the corresponding 
	 Live Now release Date time To to NOW.
     - Alternatively, if the requested release is WIP, it deletes the WIP release.
     - If the request release is any other status, output an error.
     
     Request type ROLLBACK
     - Release must either be Live Now or Live Next
     - If the requested release is Live Next, the API deletes the Live Next release. 
	 Then set the corresponding Live Now release Date time To to null
     - If the requested release is Live Now, it finds the Live Previous and deletes 
	 the Live Now release. Then it sets the Date time To of Live Previous to null. 
     - If no Live Previous is found then return an error.
     - If the request release is any other status, output an error.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.Workflow.WorkflowSignoff_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|RlsCode | Int |  | Release Code|
|SgnCode | String |  | Signoff Code|
|CmmValue | String |  | Comment for Signoff|
|CcnUsername |String  | System User  |System User |

**Return:** String with value of `success` or error

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>