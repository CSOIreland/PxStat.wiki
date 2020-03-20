[Home](Home) / [Developer](Developer) / [Database](Database-Summary)

**Database** PxStat Database Layer.

## Summary
DTOs are used as a simple Data Transfer Object in order to hold an object corresponding to the Json parameters in the API call.  Typically there is one DTO for each parameter set, however it is useful in some cases to re-use DTOs if the parameters of various API calls are similar. Where appropriate, DTO properties may be decorated with custom attributes.
The constructor is used in order to populate the DTO properties with the Request parameters.

## Next item


In this case, the DTO has two properties and the constructor is used to populate the properties from the parameters. Also note that the  LngIsoCode property takes the [LowerCase] custom attribute.