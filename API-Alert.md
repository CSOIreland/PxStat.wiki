[Home](Home) / [API](API) / [Alert](API-Alert)

### The API **Alert** An Alert is a specific system message to be communicated to users. This API enables the creation and reading of Alerts. Methods list with Parameters and Return examples.

## Read
<details>
<summary>
Read - Details
</summary>

Reads one or more Alerts, including alerts set in the future. If the Alert Code `LrtCode `parameter is passed in, then only that Alert will be returned. Otherwise, all Alerts are returned.

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `PowerUser`  

**Method:** `PxStat.System.Navigation.Alert_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LrtCode` | Integer | null| The Alert Code |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`LrtCode`| Integer  | The Alert code  |
|`LrtDatetime`| DateTime  | The Time and Date of the Alert|
|`LrtMessage`| String| The Alert Message |

</details>

<hr>

## Read Live
<details>
<summary>
Read Live - Details
</summary>

Reads one or more alerts but only if they are in the past

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.System.Navigation.Alert_API.ReadLive`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LrtCode` | Integer | 0  or empty| The Alert Code |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`LrtCode`| Integer  | The Alert code  |
|`LrtDatetime`| DateTime  | Issue Date/Time of Alert|
|`LrtMessage`| String| The Alert message |

</details>

<hr>

## Create
<details>
<summary>
Create - Details
</summary>

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User` 

**Method:** `PxStat.System.Navigation.Alert_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LrtMessage` | String |  | The Alert Message  |
|`LrtDateTime` | DateTime ('YYYY-MM-DDTHH:mm:ss')|  | Issue Date/Time of Alert (2018-12-31T00:00:00)|

**Return:** String with value of `success`

</details>

<hr>

## Update
<details>
<summary>
Update- Details
</summary>

Updates an Alert

**Authentication:** `Windows` 

**Privilege :** `Administrator`  , `Power User`  

**Method:** `PxStat.System.Navigation.Alert_API.Update`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LrtCode`| Integer  | The Alert Code  |
|`LrtMessage` | String |  | The Alert Message  |
|`LrtDateTime` | DateTime ('YYYY-MM-DDTHH:mm:ss')|  | Issue Date/Time of Alert  |

**Return:** String with value of `success`

</details>

<hr>

## Delete
<details>
<summary>
Delete - Details
</summary>

Deletes an Alert

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Power User`  

**Method:** `PxStat.System.Navigation.Alert_API.Delete`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LrtCode`| Integer  | The Alert Code  |

**Return:** String with value of `success`

</details>

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>

