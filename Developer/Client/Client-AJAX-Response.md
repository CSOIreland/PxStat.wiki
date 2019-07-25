[Home](Home) / [Developer](Developer) / [AJAX Response](Client-AJAX-Response)

This demonstrates how to deal with a **Client Side Ajax API Response** and a response from Postman with request/response examples. There are three types of responses: **response.error**, **response.data** and **exception handling**. 



### Summary
APIs are structured using the [JSON-RPC](https://en.wikipedia.org/wiki/JSON-RPC)  approach.  This means the API sends the request and the parameters in a JSON structure by using POST or GET method for all actions (including create, update and delete). In return, the response will also be a JSON structure. There are three types of responses: **response.data**, **response.error** and exception handling. 
The `response.data` will contain "data" or string with the value value "success". The  `response.error` will contain the `error` and `response.error.message`. The exception handling deals with any exceptions that may be thrown.

## Examples
* Check for a `response.error`using the JavaScript method (API Read).

Begin by checking `if(response.error)`. If this is true then display `response.error.message`.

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
This is an example of a request to delete a language using a ISO code that does not exist. This is done by executing the `Delete` method of the `Language_API` class, under the namespace `PxStat.System.Settings` with one parameter by sending the following request:<p>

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

**N.B.** The `id` can be a pseudo-random value used by the client-code in order to ensure that request can be linked to response.

As the language does not exit the system will return an error. If you're doing this in Postman, use the Body tab in the Results data to view this:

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
If no error is returned then use the AP Read method to check for data i.e. `if (response.data !== undefined)`. 
 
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