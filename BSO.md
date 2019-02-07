## Summary
A BSO is a Business System Object. This object usually concerns itself with the details of the Business rules. If a BSO is called by an API, it is usually required to inherit one of the BaseTemplate classes. 

## BSO Example 
Note the following:
* The class inherits a BaseTemplate class (BaseTemplateRead in this case)
* The constructor injects the existing request object and a new validator. Note that the Validator is specific to this BSO.
* The class must implement HasPrivilege() and Execute()
* Response.data holds the API output and returns it to the API class.