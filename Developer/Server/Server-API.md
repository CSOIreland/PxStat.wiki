[Home](Home) / [Developer](Developer) / [API](Server-API)

### Definition the **API methods** and example API call.

## Summary
The API classes contain the API methods, each of which is an entry point to the application for API clients. Typically the methods will call one of the BSO classes that inherit the BaseTemplate classes. 

## Example
    public class Comment_API 
    {
        public static dynamic Create(JSONRPC_API requestApi)
        {
            return new Comment_BSO_Create(requestApi).Create().Response;
        }

        public static dynamic Update(JSONRPC_API requestApi)
        {
            return new Comment_BSO_Update(requestApi).Update().Response;
        }

        public static dynamic Delete(JSONRPC_API requestApi)
        {
            return new Comment_BSO_Delete(requestApi).Delete().Response;
        }
    }

## Example of an API call
An API is called from an external client, using the namespace,API and method name along with any required parameters. An example is shown below:
<p>
{
    "jsonrpc": "2.0",
    "method" : "PxStat.System.Navigation.Navigation_API.Read",
    "params" : {
    	"RlsCode":188
    	},
    "id": "2"
}


<hr>

<p align="right">
<a href="#"><img src="https://user-images.githubusercontent.com/5030226/61032411-501f0c00-a3b9-11e9-8fc8-341ea30eb28c.png" width="24"></a>
</p>