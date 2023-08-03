[Home](Home) / [API](API) / [Config](API-Config)

## ReadAdmin.

Reads an API or APP configuration value.

**Authentication:** `Windows` 

**Privilege :** `Administrator`

**Method:** `PxStat.Data.Config_API.ReadAdmin`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `Version`|String |null  | The version of the configuration. If null, the Version defaults to the current version.|
| `Type`|String |null  | The type of the configuration (API or APP). If null, the Type defaults to APP.|
| `Name`|String |null | The name of the configuration. If null, returns all of the configuration|


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`result`         |String | The configuration value.|  

<hr>

## Read.

Reads an API or APP configuration value.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.Config_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `Version`|String |null  | The version of the configuration. If null, the Version defaults to the current version.|
| `Type`|String |null  | The type of the configuration (API or APP). If null, the Type defaults to APP.|
| `Name`|String | | The name of the configuration.|


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`result`         |String | The configuration value.|  

<hr>

## ReadSchema.

Reads an APP schema value.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.Config_API.ReadSchema`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `Name`|String | | The name of the  file associated with the schema.|


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`result`         |String | The schema value.|  

<hr>

## Create.

Creates or updates an API or APP configuration value.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.Config_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| `Version`|String |null  | The version of the configuration. If null, the Version defaults to the current version.|
| `Type`|String |null  | The type of the configuration (API or APP).v If null, the Type defaults to APP.|
| `Name`|String | | The name of the configuration.|
| `Value`|String | | The value of the configuration.|
| `Description`|String| null | The name of the configuration. If null, the Description defaults to a blank string.|


**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`Version`         |String | The current version.|  

<hr>