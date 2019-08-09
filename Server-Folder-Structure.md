[Home](Home) / [Developer](Developer) / [Folder Structure](Server-Folder-Structure)

### PxStat Application **Server Side folders** and code files list, includes configuration and examples.

### 1. PxParser Project

The Root folder contains all files and folders that are needed to parse Data (Px File). They can be broken
down to the following main files and folders:

### **root/**
* \PxParser\PxParser.csproj
* \PxParser\app.config
* \PxParser\NuGet.config
* \PxParser\packages.config
* \PxParser\PxDocument.cs
* \PxParser\PxInterfaces.cs
* \PxParser\PxKey.cs
* \PxParser\PxKeyword.cs
* \PxParser\PxKeywordDictionary.cs
* \PxParser\PxParser.cs
* \PxParser\PxValue.cs

***

### `\PxParser\PxParser.csproj`

The PxParser Project definition file.

### `\PxParser\app.config`

The PxParser Project file with Project configurations.

### `\PxParser\NuGet.config`

The PxParser Project file with Project NuGet Packages Manger configuration of location `packages.config`.

### `\PxParser\packages.config`

The PxParser Project file with Project NuGet Packages Manger configurations (Packages references list).

### `\PxParser\PxDocument.cs`

The PxParser Project file with class definition. The PxDocument is composed by a sequence of keyword objects (minimum of one).

### `\PxParser\PxInterfaces.cs`

The PxParser Project file with class definition. Contract for any element to be parsed by the Px Parser.

### `\PxParser\PxKey.cs`

The PxParser Project file with class definition. Represents the key in a keyword object in a Px File.

### `\PxParser\PxKeyword.cs`

The PxParser Project file with class definition. The Keyword is composed of an identifier with optional language and subkey and a value or a list of values. 

### `\PxParser\PxKeywordDictionary.cs`

The PxParser Project file with class definition. The `PxKeyword` Dictionary.

### `\PxParser\PxParser.cs`

The PxParser Project file with class definition. 

### `\PxParser\PxValue.cs`

The PxParser Project file with class definition. 

### 2. PxStat Project

The Root folder contains all files and folders that are needed to create service access point. They can be broken
down to the following main files and folders:

### **root/**

* `\\PxStat\PxStat.csproj`
* `\\PxStat\NuGet.config`
* `\\PxStat\packages.config`
* `\\PxStat\Static.config`
* `\\PxStat\Web.config`
* `\\PxStat\Web.git.config`
* `\\PxStat\Web.Live.config`
* `\\PxStat\Web.Live.git.config`
* `\\PxStat\Web.Test.config`
* `\\PxStat\Web.Test.git.config`
* `\\PxStat\Web.UAT.config`
* `\\PxStat\Web.UAT.git.config`

### `\\PxStat\PxStat.csproj`

The PxStat Project file with Project configurations.

### `\\PxStat\NuGet.config`

The PxStat Project file with Project NuGet Packages Manger configuration of location `packages.config`.

### `\\PxStat\packages.config`

The PxStat Project file with Project NuGet Packages Manger configurations (Packages references list).

### `\\PxStat\Static.config`

The PxStat Project file with Project

### `\\PxStat\Web.config`

The PxStat Project file with Project Web application configurations for `Development` Environment.

### `\\PxStat\Web.Live.config`

The PxStat Project file with Project Web application configurations for `Live` Environment.

###  `\\PxStat\Web.Test.config`

The PxStat Project file with Project Web application configurations for `Test` Environment.

###  `\\PxStat\Web.UAT.config`

The PxStat Project file with Project Web application configurations for `UAT` Environment.