## Summary
The API classes contain the API methods, each of which is an entry point to the application for API clients. Typically the methods will call one of the BSO classes that inherit the BaseTemplate classes. 

## Example
    public class Comment_API // **********This API may need to be retired*******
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
