[Home](Home) / [Developer](Developer) / [AJAX Request](Client-AJAX-Request)

### How  to make **Java Script Client-Side Ajax API Request** with configuration setup, code and request/response examples. Examples using the api.ajax.jsonrpc.request method for making Java Script Client-Side Ajax API Request. Postman request/response example for different types of API Request. 

### Summary
The PxStat APIs are structured using the [JSON-RPC](https://en.wikipedia.org/wiki/JSON-RPC)  approach. This approach means that to use the API, we send the request and the parameters in a JSON structure and we will use a POST method for all actions (including create, update and delete). In return, the response will also be a JSON structure.
[Making an API Request details](Client-Making-an-API-Request)

### 1. Making Client AJAX Request
> ### 1.1. Making Client AJAX Request Calls to the API via test application, e.g. [Postman](https://www.getpostman.com/) or [SoapUI](https://www.soapui.org/).

> ### Example request object (Postman)
> For this example, we are attempting to find out the name of a Language based on the given ISO Code **"ga"**. For this we must tell the application that we're attempting to execute the `Read` method of the `Language_API` class, under the namespace `PxStat.System.Settings` by sending the following request:<p>

```json
{
    "jsonrpc": "2.0",
    "method" : "PxStat.System.Settings.Language_API.Read",
    "params" : {
    	"LngIsoCode":"ga"
    	},
    "id": "2"
}
```

> ### Example response object (Postman)

In this case the fully qualified JSON-RPC method is `PxStat.System.Settings.Language_API.Read` and there is one parameter `"LngIsoCode":"ga"`. The `id` can be a pseudo-random value used by the client-code in order to ensure that request can be linked to response.

If the call is successful, the system will return the data as per the following example. If you're doing this on Postman, use the Body tab in the Results data to view this:

```json
{
    "jsonrpc": "2.0",
    "data": [
        {
            "LngIsoCode": "ga",
            "LngIsoName": "Irish"
        }
    ],
    "id": "2"
}
```
> ### 1.2. Making Client AJAX Request Calls to the API via java script application,
> ### 1.2.1 The java script application making Client AJAX Request Calls using method `request` from Library `api.ajax.jsonrpc`

> `api.ajax.jsonrpc.request` Method Definition:

```java script
api.ajax.jsonrpc.request = function (pAPI_URL, 
                                     pAPI_Method, 
                                     pAPI_Params, 
                                     callbackFunctionName_onSuccess, 
                                     callbackParams_onSuccess, 
                                     callbackFunctionName_onError, 
                                     callbackParams_onError, 
                                     pAJAX_Params) {
...
}
```


| Parameter | Value | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`pAPI_URL` | app.config.url.api.private | | Server API URL Access Point |
|`pAPI_Method` | "PxStat.System.Settings.Language_API.Read" | | Server API Method Name |
|`pAPI_Params` | Object | null| Request Parameter or Parameters or Object |
|`callbackFunctionName_onSuccess` | app.language.callback.readUpdate | | Client Side Callback Function Name Evoke On Success Request |
|`callbackParams_onSuccess` | Object | null| Parameter or Parameters or Object pass to `callbackFunctionName_onSuccess` Method |
|`callbackFunctionName_onError` | null | null| Callback Function Name Evoke On Error |
|`callbackParams_onError` | null | null| Callback Params On Error pass to `callbackFunctionName_onError` Method |
|`pAJAX_Params` | Boolean | true| False - Making  asynchronous call with simulation synchronous call with a spinner.  |

Example java script code using `api.ajax.jsonrpc.request` method for making Client AJAX Request:

```java script
app.language.ajax.readUpdate = function (idn) {
  api.ajax.jsonrpc.request(
    app.config.url.api.private,
    "PxStat.System.Settings.Language_API.Read",
    { LngIsoCode: idn },
    "app.language.callback.readUpdate",
    idn
  );
};
```

> ### 1.2.2  Set up Java Script Client AJAX Request:
* create Java Script for example `app.language.ajax.readUpdate` Method for specific application using `api.ajax.jsonrpc.request` method 

```java script
app.language.ajax.readUpdate = function (idn) {
```
```diff
+  api.ajax.jsonrpc.request(
  ...
  );
```
```java script
};
```

* Ensure that the correct URL is used at `api.ajax.jsonrpc.request` method pass to parameter `pAPI_URL`
Use configuration `config.json` get `app.config.url.api.private` or `app.config.url.api.public` varible by deployment environment. 

| Parameter | Value | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`pAPI_URL` | app.config.url.api.private | | Private Access Server API URL Access Point |
|`pAPI_URL` | app.config.url.api.public | | Public Access Server API URL Access Point |

```json

 (http://[your url]/api.jsonrpc/)

 ```

```java script
app.language.ajax.readUpdate = function (idn) {
  api.ajax.jsonrpc.request(
```
```diff
+    app.config.url.api.private,
```
```java script
    "PxStat.System.Settings.Language_API.Read",
    { LngIsoCode: idn },
    "app.language.callback.readUpdate",
    idn
  );
};
```


* `pAPI_Method` include required API Service method name at `api.ajax.jsonrpc.request` method 

| Parameter | Value | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`pAPI_Method` | "PxStat.System.Settings.Language_API.Read" | | Server API Method Name |

```java script
app.language.ajax.readUpdate = function (idn) {
  api.ajax.jsonrpc.request(
    app.config.url.api.private,
```
```diff
+    "PxStat.System.Settings.Language_API.Read",
```
```java script
    { LngIsoCode: idn },
    "app.language.callback.readUpdate",
    idn
  );
};
```

* `pAPI_Params` include request parameters for API service method `PxStat.System.Settings.Language_API.Read`, at `api.ajax.jsonrpc.request` method 

| Parameter | Value | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`pAPI_Params` | Object | null| Request Parameter or Parameters or Object |

```java script
app.language.ajax.readUpdate = function (idn) {
  api.ajax.jsonrpc.request(
    app.config.url.api.private,
    "PxStat.System.Settings.Language_API.Read",
```
```diff
+    { LngIsoCode: idn },
```
```java script
    "app.language.callback.readUpdate",
    idn
  );
};
```

* `callbackFunctionName_onSuccess` include Application callback method name at `api.ajax.jsonrpc.request` method 

| Parameter | Value | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`callbackFunctionName_onSuccess` | app.language.callback.readUpdate | | Client Side Callback Function Name Evoke On Success Request | 

```java script
app.language.ajax.readUpdate = function (idn) {
  api.ajax.jsonrpc.request(
    app.config.url.api.private,
    "PxStat.System.Settings.Language_API.Read",
    { LngIsoCode: idn },
```
```diff
+    "app.language.callback.readUpdate",
```
```java script
    idn
  );
};
```

* `callbackParams_onSuccess` include Application callback parameters (example: `idn`)  at `api.ajax.jsonrpc.request` method 

| Parameter | Value | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`callbackParams_onSuccess` | Object | null| Parameter or Parameters or Object pass to `callbackFunctionName_onSuccess` Method |


```java script
app.language.ajax.readUpdate = function (idn) {
   api.ajax.jsonrpc.request(
    app.config.url.api.private,
    "PxStat.System.Settings.Language_API.Read",
    { LngIsoCode: idn },
```
```java script
    "app.language.callback.readUpdate",
```
```diff
+    idn //Callback Parameter/Parameters/Object
```
```java script
  );
};
```

### 1.2.3  Client AJAX Request - Making  asynchronous call with simulation synchronous call with a spinner.
Make sure we are using `{ async: false }` for CREATE, UPDATE, DELETE, exclude for read unless you want to simulate a spinner.

| Parameter | Value | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`pAJAX_Params` | Boolean | true| False - Making  asynchronous call with simulation synchronous call with a spinner.  |

`api.ajax.jsonrpc.request` Method Definition:

```java script
api.ajax.jsonrpc.request = function (pAPI_URL, 
                                     pAPI_Method, 
                                     pAPI_Params, 
                                     callbackFunctionName_onSuccess, 
                                     callbackParams_onSuccess, 
                                     callbackFunctionName_onError, 
                                     callbackParams_onError, 
```
```diff
+                                     pAJAX_Params) {
```
```java script
...
}
```

Example Code:

```java script
app.create.language.ajax.create = function (apiParams) {
    api.ajax.jsonrpc.request(
        app.config.url.api.private,
        "PxStat.Build.PxFileBuild_API.Create",
        apiParams, //API Parameters request
        "app.create.language.callback.create",
        apiParams, //API Parameters callback
        null,
        null,
```
```diff
+        { async: false });
```


```java script
}
```

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>