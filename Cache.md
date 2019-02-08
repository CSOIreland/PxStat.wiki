## Summary
PxStat uses Memcached as a caching system. See https://memcached.org/ for details.

Memcached methods are built into the API class. Please refer to API documentation for full details

## App Configuration
The Memcached configuration is held in Web.config. The cache is usually held on a separate server.
Required Application parameters:
* API_MEMCACHED_ENABLED - Switch on [TRUE] or off [FALSE] the MemCacheD 
* API_MEMCACHED_MAX_VALIDITY - Maximum validity in number of seconds that MemCacheD can handle (30 days = 2592000). Note that this cannot be set higher than 2592000.
* API_MEMCACHED_SALSA - Salsa code to isolate the cache records form other applications or environments 

## Memcached configuration in web.config
`
<configSections>
    <sectionGroup name="enyim.com">
      <section name="memcached" type="Enyim.Caching.Configuration.MemcachedClientSection, Enyim.Caching" />
    </sectionGroup>
    <section name="appStatic" type="System.Configuration.NameValueSectionHandler" />
  </configSections>

 <enyim.com>
    <memcached protocol="Binary">
      <servers>
        <!-- N.B. Make sure you use the same ordering of nodes in every configuration you have -->
        <add address="[ip address]" port="[port]" />
      </servers>
      <socketPool minPoolSize="10" maxPoolSize="20" connectionTimeout="00:00:10" deadTimeout="00:00:10" />
    </memcached>
  </enyim.com>`



## API caching
Two custom attributes have been created to ensure that selected APIs will always have specific caching behaviour:
* CacheRead - This means that the API will always try to read a cache before going to the database. If no cached data is found then the database is read and a cache is created from the result. The property CAS_REPOSITORY must be set to a specific identifying value when asserting this attribute. This attribute is applied only to Read APIs.
* CacheFlush - This means that the API will always flush the cache after successful completion. The property CAS_REPOSITORY must be set to a specific identifying value when asserting this attribute. This attribute is applied only to Create, Update and Delete APIs.

