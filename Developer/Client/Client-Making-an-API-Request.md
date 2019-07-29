[Home](Home) / [Developer](Developer) / [Making an API Request](Client-Making-an-API-Request)

This demonstrates how to make a Client Side Ajax API Request and a request using Postman with request/response example.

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

**N.B.** If you wish to view this in a more conventional way in Postman, select JSON from the text drop down list. This will render the result with a more visually appealing structure.
