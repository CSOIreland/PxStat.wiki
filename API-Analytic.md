## Read
Reads one or more Alerts, including alerts set in the future.

**Authentication:** `Windows` 

**Privilege :** `PowerUser`  

**Method:** `PxStat.System.Navigation.Alert.Alert_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LrtCode` | Integer |  |  |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`LrtCode`  | Integer  |   |

## ReadLive
Reads one or more alerts but only if they are in the past

**Authentication:** `Windows` 

**Privilege :** `PowerUser` or `Moderator` 

```diff
- ????? - Should this be the same as read??????? is this active???
```

**Method:** `PxStat.System.Navigation.Alert.Alert_API.ReadLive`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`` |  |  |  |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|``   |   |   |
|``   |   |   |
|``   |   |   |




