[Home](Home) / [Developer](Developer) / [AJAX Response](Client-AJAX-Response)

###  How  to check **Client Side Ajax API Response** in Java Script Client Side Code. Code statement check for **response.error**, **response.error.message**, **response.data** and handle Response exception. Postman request/response examples for different types of API Request. 

### Summary
The PxStat APIs are structured using the [JSON-RPC](https://en.wikipedia.org/wiki/JSON-RPC)  approach. This approach means that to use the API, we send the request and the parameters in a JSON structure and we will use a POST method for all actions (including create, update and delete). In return, the response will also be a JSON structure.
The Client AJAX Response `response.data` will contain "data" or string with value "success" (`app.constant.js` = > `C_APP_API_SUCCESS`). The Client AJAX Response `response.error` will contain the `error` and `response.error.message` message in the case of error scenario.

### 1. For Client AJAX response, set check response.error as below:
* #### Read Application java script method (API Read)

For reading data for display (API Read Method) add if statement `if (response.error)`. In case `response.error` return value display `response.error.message` message.

```java script
app.language.callback.read = function (response) {
```
```diff
+  if (response.error) {
+   // Handle the Error in the Response first
+   api.modal.error(response.error.message);
```

```java script
  } else if (response.data !== undefined) {
    // Handle the Data in the Response then
    app.language.drawDatatable(response.data);
  }
  // Handle Exception
  else api.modal.exception(C_APP_API_AJAX_EXCEPTION);
};
```
> ### Example `Request` object Delete (Scenario: delete non existent record)
> For this example, we are attempting to find out the name of a Language based on the given ISO Code **"xxxxx"**. For this we must tell the application that we're attempting to execute the `Delete` method of the `Language_API` class, under the namespace `PxStat.System.Settings` by sending the following request:<p>

```json
{
    "jsonrpc": "2.0",
    "method": "PxStat.System.Settings.Language_API.Delete",
    "params": {
        "LngIsoCode": "xxxxx"
    },
    "id": "2"
}
```

> ### Example `Response` object Delete (Scenario: delete non existent record)

> In this case the fully qualified JSON-RPC method is `PxStat.System.Settings.Language_API.Delete` and there is one parameter `"LngIsoCode":"xxxxx"`. The `id` can be a pseudo-random value used by the client-code in order to ensure that request can be linked to response.

> In this case scenario the call is unsuccessful, the system will return the data as per the following example. If you're doing this on Postman, use the Body tab in the Results data to view this:

```json
{
    "jsonrpc": "2.0",
    "error": {
        "code": -32099,
        "message": "Validation failed. Please review your input."
    },
    "id": "2"
}
```

### 2. For Client AJAX response, set check response.data as below:
* #### Read Application java script method (API Read)

For reading data for display (API Read Method) add if statement `if (response.data !== undefined)`

```java script
app.language.callback.read = function (response) {
  if (response.error) {
    // Handle the Error in the Response first
    api.modal.error(response.error.message);
```
```diff
+  } else if (response.data !== undefined) {
+    // Handle the Data in the Response then
+    app.language.drawDatatable(response.data);
  }
```
```java script
  // Handle Exception
  else api.modal.exception(C_APP_API_AJAX_EXCEPTION);
};
```

> ### Example API Read (Postman)

> ### Example `Request` object Method Read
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

> ### Example `Response` object Method Read (Postman)

> In this case the fully qualified JSON-RPC method is `PxStat.System.Settings.Language_API.Read` and there is one parameter `"LngIsoCode":"ga"`. The `id` can be a pseudo-random value used by the client-code in order to ensure that request can be linked to response.

> If the call is successful, the system will return the data as per the following example. If you're doing this on Postman, use the Body tab in the Results data to view this:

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


* #### Read Application java script method (API Read) Scenario where the `data` might be not returned (Example: Update/Edit record)

For reading data for update record (API Read Method) add if statement `if (response.data)`

```java script
app.language.callback.readUpdate = function (response, idn) {
  if (response.error) {
    api.modal.error(response.error.message);
  }
```
```diff
+  else if (!response.data) {
+    api.modal.information(C_APP_API_AJAX_NODATA);
+  }
```  
```java script
    // Define Validation for Update/Edit
    app.language.validation.update();
  }
  else api.modal.exception(C_APP_API_AJAX_EXCEPTION);
};

```

* #### Application java script method Scenario where the data return `success` (Example: API Create/Update/Delete)

For reading data for update record (API  Create/Update/Delete Method) add if statement `if (response.data == C_APP_API_SUCCESS)`

```java script
app.language.callback.create = function (response, callbackParam) {
  app.language.ajax.read();
  if (response.error) {
    api.modal.error(response.error.message);
```
```diff
+  } else if (response.data == C_APP_API_SUCCESS) {
+    $("#language-modal-create").modal("hide");
+    api.modal.success(app.library.message.successCreate(callbackParam.LngIsoCode));
```
```java script
  } else api.modal.exception(C_APP_API_AJAX_EXCEPTION);
};
```

> ### Example `Request` object Create (Postman) - the data return `success`
> For this example, we are attempting to find out the name of a Language based on the given ISO Code **"rr"**. For this we must tell the application that we're attempting to execute the `Create` method of the `Language_API` class, under the namespace `PxStat.System.Settings` by sending the following request:

```json
{
    "jsonrpc": "2.0",
    "method": "PxStat.System.Settings.Language_API.Create",
    "params": {
        "LngIsoCode": "rr",
        "LngIsoName": "rr"
    },
    "id": "2"
}
```

> ### Example `Response` object Create (Postman)

> In this case the fully qualified JSON-RPC method is `PxStat.System.Settings.Language_API.Create` and there is one parameter `"LngIsoCode":"rr"`. The `id` can be a pseudo-random value used by the client-code in order to ensure that request can be linked to response.

> If the call is successful, the system will return the data as per the following example. If you're doing this on Postman, use the Body tab in the Results data to view this:

```json
{
    "jsonrpc": "2.0",
    "data": "success",
    "id": "2"
}
```

<hr>

### 3. For Client AJAX response, handle exception as below:
* #### Read Application java script method (API Read)

For reading data for display (API Read Method) add else statement for handle exception. 
In case of exception display model `api.modal.exception(C_APP_API_AJAX_EXCEPTION);` with `C_APP_API_AJAX_EXCEPTION` message.

Configuration file `app.constant.js`:

`const C_APP_API_AJAX_EXCEPTION = "An unexpected error has occurred. Please try again.";`

```java script
app.language.callback.read = function (response) {
  if (response.error) {
   // Handle the Error in the Response first
   api.modal.error(response.error.message);

  } else if (response.data !== undefined) {
    // Handle the Data in the Response then
    app.language.drawDatatable(response.data);
  }
```
```diff
+  // Handle Exception
+  else api.modal.exception(C_APP_API_AJAX_EXCEPTION);
```
```java script
};
```

<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>