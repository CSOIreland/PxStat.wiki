## Read
Returns the Matrix for a given release code and language

**Authentication:** `Windows` 

**Privilege :**  `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.Matrix_API.Read`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`LngIsoCode` | String  |  | |
|`RlsCode`    | Integer |  | |

**Return:** `Array` [ `Object` ]

| Name | Type |  Description  |
| :--- | :--- |  :--- | 
|`MtrCode`|String | Matrix Identifier |
|`MtrTitle`     | String| Matrix Title |
|`MtrNote`     |String | Matrix Note |
|`MtrOfficialFlag`     |Boolean | Matrix Official Flag |
|`MtrInput`     | String| Matrix data content |
|`CcnUsernameCreate`     |String | AD username that created the Matrix |
|`DtgCreateDatetime`     |DateTime | Date and time of Matrix creation |
|`CcnUsernameUpdate`     |String |AD username that most recently updated the Matrix|
|`DtgUpdateDatetime`     |DateTime | Date and time of the most recent Matrix update |
|`RlsCode`     |Int |Release code  |
|`RlsVersion`     |Int |Release version  |
|`RlsRevision`     |Int |Release revision  |
|`RlsLiveFlag`     |Boolean |Live flag indicator  |
|`RlsLiveDatetimeFrom`     | DateTime|Start date and time of Release  |
|`RlsLiveDatetimeTo`     |DateTime | End date and time of Release |
|`RlsDependencyFlag`     |Boolean | Dependency Flag indicator  |
|`RlsEmergencyFlag`     |Boolean |Emergency Flag indicator  |
|`RlsReservationFlag`     |Boolean |Reservation Flag indicator  |
|`RlsArchiveFlag`     |Boolean |Archive Flag indicator  |
|`RlsAnalyticalFlag`     |Boolean |Analytical Flag indicator  |
|`RlsAlertFlag`     | Boolean|Alert Flag indicator  |
|`LngIsoCode`     | String|ISO Language code of Matrix  |
|`LngIsoName`     | String|Name of the Language of the Matrix  |
|`CprValue`     | String|Copyright value  |
|`CprCode`     |String |Copyright code  |
|`FrqValue`     |String |Frequency value  |
|`FrqCode`     |String |Frequency code  |
|`FrmType`     |String |Format type  |
|`FrmVersion`     |String |Format version  |
|`GrpCode`     |String |Group code  |
|`GrpName`     |String |Group name |
|`GrpContactName`     |String | Group contact name |
|`GrpContactPhone`     |String | Group contact phone number |
|`GrpContactEmail`     |String | Group contact email |
|`CmmCode`     |Int | Comment code |
|`CmmValue`     |String | Comment value |
|`SbjCode`     | Int|Subject code  |
|`SbjValue`     | String|Subject value  |
|`PrcCode`     |Int  |Product code |
|`PrcValue`     | String|Product value  |


## ReadCodeList
Returns the list of matrices base on the user profile

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User` 

**Method:** `PxStat.Data.Matrix_API.ReadCodeList`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
|None|

**Return:** `Array` [ `MtrCode` ]

| Name | Type |   Description  |
| :--- | :--- |   :--- | 
|`MtrCode` | String | Matrix Code |





## Read Dataset
 

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

PxStat.Data.Matrix_API.ReadDataset

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| matrix| String |  | Matrix Code|
| release| Int |  |Release ID |
| language| String |  |ISO Language code |
|format | String |  | Data Format*|
| role| Role|  | Role|
|dimension | Dimension  |  | Dimensions for read|

**Return:** `Dataset`

*Valid values: "px","csv","json-stat"

Note - The format of the returned dataset depends on the Dataset "format" parameter supplied.

## ReadMetadata
Reads the Matrix metadata

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

PxStat.Data.Matrix_API.ReadMetadata

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| matrix| String |  | Matrix Code|
| release| Int |  |Release ID |
| language| String |  |ISO Language code |
|format | String |  | Data Format|
| role| Role|  | Role|
|dimension | Dimension  |  | Dimensions for read|


**Return:** Metadata


## Validate
Validates a .px file

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** `PxStat.Data.Matrix_API.Validate`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| FileName|String  | |The px filename |
| MtrInput|String  | |The contents of the px file |
|GrpCode |String  | |The Group code |

**Return:** `success` or `error`


## Create
Creates a matrix from the contents of a .px file

**Authentication:** `Windows` 

**Privilege :** `Administrator` , `Moderator` , `Power User`  

**Method:** **Method:** `PxStat.Data.Matrix_API.Create`

**Parameters:**

| Name | Type | Default | Description  |
| :--- | :--- | :--- | :--- | 
| FileName|String  | |The px filename |
| MtrInput|String  | |The contents of the px file |
|GrpCode |String  | |The Group code |

**Return:** `success` or `error`




