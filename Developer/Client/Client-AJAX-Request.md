[Home](Home) / [Developer](Developer) / [AJAX Request](Client-AJAX-Request)

This demonstrates how to make a Client Side Ajax API Request and a request using Postman with request/response examples.

### Summary
APIs are structured using the [JSON-RPC](https://en.wikipedia.org/wiki/JSON-RPC)  approach. This means the API sends the request and the parameters in a JSON structure by using  **POST** or **GET** method for all actions (including create, update and delete) against the `api.jsonrpc` endpoint as shown in the handler below. In return, the response will also have a JSON structure.


```xml
<handlers>
    <!-- Add the handler to instruct IIS to serve the JSON RPC webservice requests -->
    <add verb="POST,GET" path="api.jsonrpc" name="API" type="API.JSONRPC" />
</handlers>
```

More information about the ***Client API Library*** see [Client API Library](https://github.com/CSOIreland/Client-API-Library/wiki).

More information about the ***Server API Library*** see [Server API Library](https://github.com/CSOIreland/Server-API-Library/wiki/API-Library).

### Practicalities
Calls to the API will typically be from a structured front-end. However, you may also need to test the API prior to integrating it in a project. For this, use a dedicated test application, e.g. [Postman](https://www.getpostman.com/) or [SoapUI](https://www.soapui.org/).

If you are using Postman, set the following items for the request:
* Ensure that the correct URL is used
* Set the HTTP method to POST in the drop-down list
* If the API method requires a `Windows` authentication follow the next steps:
    * In the Authorization tab, choose NTLM Authentication
    * Enter your `username` (without the domain), `password` and `domain` in the relevant fields
    * Under the "Advanced" option, enter your `domain`: do not include it in your `username`
* In the Body tab, enable the "Raw" radio button and change the text type to JSON(application/json)
* Compose the JSON call in the text window and press Send

You may also make a JSON-RPC call via a browser (this will, de facto, be a GET request).  Type the following into the URL window of the browser:<p>

```json
http://[your url]/api.jsonrpc/?data={"jsonrpc": "2.0", "method" : "PxStat.System.Settings.Language_API.Read", "params" : { "LngIsoCode":"ga" }, "id": "1" }
```
 
### Example
For this example, we want to find the name of a Language based on the given ISO Code **"ga"**. For this we must tell the application to execute the `Read` method of the `Language_API` class, under the namespace `PxStat.System.Settings` by sending the following request:<p>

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

In this case the fully qualified JSON-RPC method is `PxStat.System.Settings.Language_API.Read` with one parameter `"LngIsoCode":"ga"`. The `id` can be a pseudo-random value used by the client-code in order to ensure that request can be linked to the response.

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

**N.B.** If you wish to view this in a more conventional way in Postman, select JSON from the text drop down list. This will render the result with a more visually appealing structure



### Client AJAX Request Calls to the API via java script application,
 The java script application makes Client AJAX Request Calls using the method `request` from an application Library `api.ajax.jsonrpc`

 Method Definition for a request : `api.ajax.jsonrpc.request` 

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


| Parameter | Value | Default | Description |
| :--- |:--- |:--- | :--- | 
|`pAPI_URL`| app.config.url.api.private||Server API URL Access Point|
|`pAPI_Method`| "PxStat.System.Settings.Language_API.Read"| |Server API Method Name |
|`pAPI_Params`| Object| null | Request Parameter or Parameters or Object |
|`callbackFunctionName_onSuccess`  app.language.callback.readUpdate | | Client Side Callback Function Name Evoke On Success Request|
|`callbackParams_onSuccess` | Object | null| Parameter or Parameters or Object pass to `callbackFunctionName_onSuccess` Method |
|`callbackFunctionName_onError` | null | null| Callback Function Name Evoke On Error |
|`callbackParams_onError` | null | null | Callback Params On Error pass to `callbackFunctionName_onError` Method |
|`pAJAX_Params` | Boolean | true | False - Making  asynchronous call with simulation synchronous call with a spinner.|


## Examples

 Example of JavaScript code using `api.ajax.jsonrpc.request` method to make Client AJAX Request:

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

 ### Set up Java Script Client AJAX Request:
* Java Script method `app.language.ajax.readUpdate`  for a specific application using `api.ajax.jsonrpc.request` method: 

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

* Ensure that the correct URL is used in `api.ajax.jsonrpc.request` method to pass the parameter `pAPI_URL`
Use `config.json`to get the `app.config.url.api.private` or `app.config.url.api.public` variable from the deployed environment. 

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


* `pAPI_Method` includes required API Service method name in the `api.ajax.jsonrpc.request` method 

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

* `pAPI_Params` includes request parameters for API service method `PxStat.System.Settings.Language_API.Read`, in `api.ajax.jsonrpc.request` method 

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

* `callbackFunctionName_onSuccess` includes the Applications callback method name in `api.ajax.jsonrpc.request` method 

| Parameter | Value | Default | Description  |
| :--- | :--- | :--- | :--- | 
|`callbackFunctionName_onSuccess` | app.language.callback.readUpdate | | Client Side Callback Function Name is Evoked On Success Request | 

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

* `callbackParams_onSuccess` includes the Applications callback parameters (example: `idn`)  in `api.ajax.jsonrpc.request` method 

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

###  Client AJAX Request - Make asynchronous call with simulation synchronous call with a spinner.
Make sure to use`{ async: false }` for CREATE, UPDATE, DELETE, exclude for read unless you want to simulate a spinner.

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

**Example Code :**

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