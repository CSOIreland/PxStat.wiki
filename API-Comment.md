## Create
 Entry point to the API method - Creates a Comment 

**Authentication:** `Windows` 

**Privilege :** `Administrator`, `Power User` 

**Method:** `PxStat.Workflow.Comment.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CmmValue` | String  | null| The Comment value  |
|CcnUsername |String  | System User  |System User |

**Return:** String with value of `success` or error

## Update
 Entry point to the API method - Updates a Comment 

**Authentication:** `Windows` 

**Privilege :** `Administrator`, `Power User` 

**Method:** `PxStat.Workflow.Comment.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CmmCode` | Integer| null| The Comment code |
|`CmmValue` | String  | null| The Comment value  |
|CcnUsername |String  | System User  |System User |

**Return:** String with value of `success` or error


## Delete
 Entry point to the API method - Deletes a Comment 

**Authentication:** `Windows` 

**Privilege :** `Administrator`, `Power User` 

**Method:** `PxStat.Workflow.Comment.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`CmmCode` | Integer| null| The Comment code |
|CcnUsername |String  | System User  |System User |

**Return:** String with value of `success` or error