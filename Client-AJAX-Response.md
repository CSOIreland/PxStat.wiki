### Client AJAX Response

### Summary
The PxStat APIs are structured using the [JSON-RPC](https://en.wikipedia.org/wiki/JSON-RPC)  approach. This approach means that to use the API, we send the request and the parameters in a JSON structure and we will use a POST method for all actions (including create, update and delete). In return, the response will also be a JSON structure.
The Client AJAX Response will contain "data" or string with value "success" (`app.constant.js` = > `C_APP_API_SUCCESS`).

### For Client AJAX response, set check response.data as below:
* #### Read Application java script method (API Read)

For reading data for display (API Read Method) add if statement `if (response.data !== undefined)`

```java script
app.language.callback.read = function (response) {
  if (response.error) {
    // Handle the Error in the Response first
    api.modal.error(response.error.message);
  } else if (response.data !== undefined) {
    // Handle the Data in the Response then
    app.language.drawDatatable(response.data);
  }
  // Handle Exception
  else api.modal.exception(C_APP_API_AJAX_EXCEPTION);
};
```

* #### Read Application java script method (API Read) for Update/Edit record

For reading data for update record (API Read Method) add if statement `if (response.data)`

```java script

app.language.callback.readUpdate = function (response, idn) {
  if (response.error) {
    api.modal.error(response.error.message);
  }
  else if (!response.data) {
    api.modal.information(C_APP_API_AJAX_NODATA);
  }
  else if (response.data) {
     //Process data    
     response.data = response.data[0];
    } else {
      api.modal.exception(C_APP_API_AJAX_NODATA);
    }
    // Define Validation for Update/Edit
    app.language.validation.update();
  }
  else api.modal.exception(C_APP_API_AJAX_EXCEPTION);
};

```

* #### Create/Update/Delete Application java script method (API Create/Update/Delete)

For reading data for update record (API  Create/Update/Delete Method) add if statement `if (response.data == C_APP_API_SUCCESS)`

```java script
app.language.callback.create = function (response, callbackParam) {
  app.language.ajax.read();
  if (response.error) {
    api.modal.error(response.error.message);
  } else if (response.data == C_APP_API_SUCCESS) {
    $("#language-modal-create").modal("hide");
    api.modal.success(app.library.message.successCreate(callbackParam.LngIsoCode));
  } else api.modal.exception(C_APP_API_AJAX_EXCEPTION);
};
```
<hr>

## 1. Example API Read

### Example request object Read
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

### Example response object Read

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
<hr>

## 2. Example API Create

### Example request object Create
For this example, we are attempting to find out the name of a Language based on the given ISO Code **"rr"**. For this we must tell the application that we're attempting to execute the `Create` method of the `Language_API` class, under the namespace `PxStat.System.Settings` by sending the following request:<p>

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

### Example response object Create

In this case the fully qualified JSON-RPC method is `PxStat.System.Settings.Language_API.Create` and there is one parameter `"LngIsoCode":"rr"`. The `id` can be a pseudo-random value used by the client-code in order to ensure that request can be linked to response.

If the call is successful, the system will return the data as per the following example. If you're doing this on Postman, use the Body tab in the Results data to view this:

```json
{
    "jsonrpc": "2.0",
    "data": "success",
    "id": "2"
}
```
<hr>

## 3. Example API Delete (Scenario: delete non existent record)

### Example request object Delete (Scenario: delete non existent record)
For this example, we are attempting to find out the name of a Language based on the given ISO Code **"xxxxx"**. For this we must tell the application that we're attempting to execute the `Delete` method of the `Language_API` class, under the namespace `PxStat.System.Settings` by sending the following request:<p>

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

### Example response object Delete (Scenario: delete non existent record)

In this case the fully qualified JSON-RPC method is `PxStat.System.Settings.Language_API.Delete` and there is one parameter `"LngIsoCode":"xxxxx"`. The `id` can be a pseudo-random value used by the client-code in order to ensure that request can be linked to response.

In this case scenario the call is unsuccessful, the system will return the data as per the following example. If you're doing this on Postman, use the Body tab in the Results data to view this:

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

<hr>

<p align="right">
<a href="#client-ajax-response">Top <i class="fa fa-chevron-up" aria-hidden="true"></i></a>
</p>