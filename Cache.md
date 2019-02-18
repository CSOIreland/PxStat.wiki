## Summary
PxStat uses Memcached as a caching system. See https://memcached.org/ for details. You can find a Memcached tutorial at https://www.tutorialspoint.com/memcached/index.htm.

Memcached methods are built into the API class. Please refer to API documentation for full details

## App Configuration
The Memcached configuration is held in Web.config. The cache is usually held on a separate server.
Required Application parameters:
* API_MEMCACHED_ENABLED - Switch on [TRUE] or off [FALSE] the MemCacheD 
* API_MEMCACHED_MAX_VALIDITY - Maximum validity in number of seconds that MemCacheD can handle (30 days = 2592000). Note that this cannot be set higher than 2592000.
* API_MEMCACHED_SALSA - Salsa code to isolate the cache records form other applications or environments 

The address and port values must be set in the Memcached config section.

## API caching
Two custom attributes have been created to ensure that selected APIs will always have specific caching behaviour:
* CacheRead - This means that the API will always try to read a cache before going to the database. If no cached data is found then the database is read and a cache is created from the result. The property CAS_REPOSITORY must be set to a specific identifying value when asserting this attribute. This attribute is applied only to Read APIs.
* CacheFlush - This means that the API will always flush the cache after successful completion. The property CAS_REPOSITORY must be set to a specific identifying value when asserting this attribute. This attribute is applied only to Create, Update and Delete APIs.

