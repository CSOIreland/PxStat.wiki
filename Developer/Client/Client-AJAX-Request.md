### Client AJAX Request

### Summary
The PxStat APIs are structured using the [JSON-RPC](https://en.wikipedia.org/wiki/JSON-RPC)  approach. This approach means that to use the API, we send the request and the parameters in a JSON structure and we will use a POST method for all actions (including create, update and delete). In return, the response will also be a JSON structure.
[Making an API Request details](Client-Making-an-API-Request)

### 1. Making Client AJAX Request
1.1. Making Client AJAX Request Calls to the API via test application, e.g. [Postman](https://www.getpostman.com/) or [SoapUI](https://www.soapui.org/).





`api.ajax.jsonrpc.request` Method Definition:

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
        { async: false });
}
```

for Client AJAX Request, set the following items for the request:
* create java script method Method for specific application using `api.ajax.jsonrpc.request` method 

Example:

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

* Ensure that the correct URL is used from configuration `config.json` by deployment environment file 

```json

 (http://[your url]/api.jsonrpc/)

 ```

> - `app.config.url.api.private` - private API service URL.
> - `app.config.url.api.public` - public API service URL.

* include required API Service method name at `api.ajax.jsonrpc.request` method 

```java script
 "PxStat.System.Settings.Language_API.Read",
```

* include required request parameters for API service method `PxStat.System.Settings.Language_API.Read`, at `api.ajax.jsonrpc.request` method 

```java script
 { LngIsoCode: idn },
```

* include Application callback parameters (example: `idn`)  at `api.ajax.jsonrpc.request` method 


```java script
app.language.ajax.readUpdate = function (idn) {
   api.ajax.jsonrpc.request(
    app.config.url.api.private,
    "PxStat.System.Settings.Language_API.Read",
    { LngIsoCode: idn },
    "app.language.callback.readUpdate",
    idn //Callback Parameter/Parameters/Object
  );
};
```

* include required Application callback method name at `api.ajax.jsonrpc.request` method 
```java script
"app.language.callback.readUpdate",
```
 
### Example request object
For this example, we are attempting to find out the name of a Language based on the given ISO Code **"ga"**. For this we must tell the application that we're attempting to execute the `Read` method of the `Language_API` class, under the namespace `PxStat.System.Settings` by sending the following request:<p>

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

### Example response object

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

### Client AJAX Request - Sync request
Make sure we are using `{ async: false }` for CREATE, UPDATE, DELETE, exclude for read unless you want to simulate a spinner.

`api.ajax.jsonrpc.request` Method Definition:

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
        { async: false });
}
```

<hr>

<p align="right">
<a href="#client-ajax-request">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>