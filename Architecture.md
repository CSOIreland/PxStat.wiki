# Architecture

The system is based on a **4 Tiers** architecture:
1. Client
2. Server
3. Cache
4. DB

### Client
The Client tier provides the user's interface based on the **Bootstrap 4** and **JQuery 3** frameworks (`HTML5`/`Javascript`/`CSS`).

### Server
The Server tier powers the Web-Services (API) through the `public `(anonymous) and `private `(authenticated) interfaces.
The  server-side language used is **C#** (.NET 4.7.2)

### Cache
The Cache tier enable the server-side caching, to speed up Web-Service requests and lower the workload on the DB.
The technology behind is **MemCacheD**

### DB
The Database tier is based on **SQL Server 2016** (Standard Edition) or higher.
This version (or higher) can shipped with the [Always Encrypted](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine?view=sql-server-2016) feature to enable _Confidential Computing_.

