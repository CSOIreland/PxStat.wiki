[Home](Home) / [Developer](Developer) / [Database](Database-Summary)

**Database** PxStat Database Tier.

## Summary
PxStat uses SQL Server 2016 as a database layer. All data is persisted in the database, however frequently used datasets may be cached in the server layer (see under caching section).

## General Methods
All database interactions are mediated via the server layer, i.e. there is no access to the database other than via the application. Methods to Create, Read, Update and Delete data are implemented via stored procedures which are called from the server layer. ORM is not implemented in PxStat.

## Connecting from the Server Layer to the Database Layer
Database connection from the Server Layer is mediated via the [Server API Library](https://github.com/CSOIreland/Server-API-Library)