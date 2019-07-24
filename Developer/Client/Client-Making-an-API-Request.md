[Home](Home) / [Developer](Developer) / [Making an API Request](Client-Making-an-API-Request)

### **Client Side Ajax API Request** and Postman configuration with request/response example.

### Summary
APIs are structured using the [JSON-RPC](https://en.wikipedia.org/wiki/JSON-RPC)  approach. This means the API sends the request and the parameters in a JSON structure and a **POST** method for all actions (including create, update and delete). In return, the response will also have a JSON structure.

**N.B.** The **GET** method is also enabled. It is recommended to use it only for debugging or URL ReWrite (i.e.  if you want to provide shortcuts or backward compatibility with a previous system).
You can change the `verb `in the `handlers `section of the `Web.config`


```xml
<handlers>
    <!-- Add the handler to instruct IIS to serve the JSON RPC webservice requests -->
    <add verb="POST,GET" path="api.jsonrpc" name="API" type="API.JSONRPC" />
</handlers>
```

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

You may wish to view this in a more conventional way in Postman. In order to do this, select JSON from the text drop down list. This will render the result with a more visually appealing structure.
