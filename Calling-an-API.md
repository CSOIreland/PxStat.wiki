### Summary
The PxStat APIs are structured using the JSON-RPC approach. This approach means that to use the API, we send the request and the parameters in a JSON structure and we will use a POST or GET method for all actions (including update and delete). In return, the response will also be a JSON structure.

### Practicalities
Calls to the API will typically be from a structured front-end. However, you may also need to test the API prior to integrating it in a project. For this, a good approach is to use a dedicated test application, e.g. Postman (https://www.getpostman.com/) or SoapUI (https://www.soapui.org/).

If you are using Postman, set the following items for the request:
* Ensure that the correct url is in the url bar
* Set the HTTP method to POST in the drop-down list
* In the Authorization tab, choose NTLM Authentication
* Enter your username and password in the relevant fields
* Under the "Advanced" option, enter the domain in the domain field and do not include it in your username
* In the Body tab, enable the "Raw" radio button and change the text type to JSON(application/json)
* Compose the JSON call in the text window and press Send

You may also make a Json-Rpc call via a browser (this will, de facto, be a GET request and you may need to be already logged onto the same domain as the API). Type the following into the url window of the browser:<p>
`http://[your url]/api.jsonrpc/?data={"jsonrpc": "2.0", "method" : "PxStat.System.Settings.Language_API.Read", "params" : { "LngIsoCode":"ga" }, "id": "1" }`
 
### Example
For this example, we are attempting to read a Language. For this we must tell the application that we're attempting to execute the Read method of the Language_API and we must send the required parameters.

For our example, the call is as follows:<p>
`{
    "jsonrpc": "2.0",
    "method" : "PxStat.System.Settings.Language_API.Read",
    "params" : {
    	"LngIsoCode":"ga"
    	},
    "id": "2"
}`
<p>

In this case the fully qualified method is `PxStat.System.Settings.Language_API.Read` and there is one parameter, i.e. `"LngIsoCode":"ga"`. The "id" is a value used by the client in order to ensure that requests are linked to responses. It may be any value that the client user chooses.

If the call is successful, the system will return the data as per the following example. If you're doing this on Postman, use the Body tab in the Results data to view this:

`{"jsonrpc":"2.0","data":[{"LngIsoCode":"ga","LngIsoName":"Irish"}],"id":"2"}`

You may wish to view this in a more conventional way in Postman. In order to do this, select JSON from the text drop down list. This will render the result with a more visually appealing structure.
