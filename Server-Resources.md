[Home](Home) / [Developer](Developer) / [Resources](Server-Resources)

### 1. Solution Reference
The **Server API Library** Solution need to be compile and use as reference at The PxStat Application C# Solution (PxStat Project). ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)

![image](https://user-images.githubusercontent.com/5030226/61854214-88444580-aeb5-11e9-94bf-42170bcd1c5f.png)


More details about Server API Library Installation at [Server API Library Installation](https://github.com/CSOIreland/Server-API-Library/wiki/Server-API-Library-Installation).


### 2. Solution Package References
The **Server API Library** Solution need to include Package References as listed below: ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)

The `NuGet Package Manager` ![RequiredOK](https://user-images.githubusercontent.com/5030226/61056269-ed466880-a3ea-11e9-83e4-0e9888b6785e.png)

For more detail see [Developer-Tools](https://github.com/CSOIreland/PxStat/wiki/Developer-Tools) section `NuGet Package Manager`

### External Resource List.
* API.Library.4.0.1 - [The CSO API library](https://github.com/CSOIreland/Server-API-Library/wiki/Server-API-Library-Installation)
* CodeKicker.BBCode.5.0.0.0 - Library for BBCode functions. [BBCode](https://github.com/CSOIreland/PxStat/tree/master/server/packages/CodeKicker.BBCode.5.0.0.0/lib/net35)
* DeviceDetector.NET.3.11.6 - Detection of calling devices. [DeviceDetector](https://www.nuget.org/packages/DeviceDetector.NET/)
* DocumentFormat.OpenXml.2.10.0 - Used for creating XLSX files. [OpenXml](https://www.nuget.org/packages/DocumentFormat.OpenXml/2.10.0)
* EnyimMemcached.2.16.0 - Used for the MemcacheD caching platform [EnyimMemcached](https://www.nuget.org/packages/EnyimMemcached/)
* FluentValidation.8.4.0 - Validation library. [FluentValidation](https://www.nuget.org/packages/FluentValidation/8.4.0)
* log4net.2.0.8 - Logging library. [log4net](https://www.nuget.org/packages/log4net/)
* Microsoft.CodeDom.Providers.DotNetCompilerPlatform.2.0.1 - Roslyn compiler package [DotNetCompilerPlatform](https://www.nuget.org/packages/Microsoft.CodeDom.Providers.DotNetCompilerPlatform)
* Microsoft.Net.Compilers.2.10.0 - Compiler [Microsoft.Net.Compilers](https://www.nuget.org/packages/Microsoft.Net.Compilers/2.10.0)
* Newtonsoft.Json.12.0.2 - Json helper library [Newtonsoft](https://www.nuget.org/packages/Newtonsoft.Json/)
* Pidgin.2.2.0 - Parser library used for parsing Px files [Pidgin](https://www.nuget.org/packages/Pidgin/2.2.0)
* YamlDotNet.6.0.0 - Helper library for DeviceDetector [YamlDotNet](https://www.nuget.org/packages/YamlDotNet/6.0.0)


### Content of \PxStat\packages.config file.

```xml
<?xml version="1.0" encoding="utf-8"?>
<packages>
  <package id="DeviceDetector.NET" version="3.11.6" targetFramework="net472" />
  <package id="EnyimMemcached" version="2.16.0" targetFramework="net472" />
  <package id="FluentValidation" version="8.4.0" targetFramework="net472" />
  <package id="HtmlAgilityPack" version="1.11.7" targetFramework="net472" />
  <package id="log4net" version="2.0.8" targetFramework="net472" />
  <package id="Microsoft.ApplicationInsights" version="2.10.0" targetFramework="net472" />
  <package id="Microsoft.ApplicationInsights.Agent.Intercept" version="2.4.0" targetFramework="net472" />
  <package id="Microsoft.ApplicationInsights.DependencyCollector" version="2.9.0" targetFramework="net472" />
  <package id="Microsoft.ApplicationInsights.JavaScript" version="0.22.9-build00167" targetFramework="net472" />
  <package id="Microsoft.ApplicationInsights.Log4NetAppender" version="2.10.0" targetFramework="net472" />
  <package id="Microsoft.ApplicationInsights.PerfCounterCollector" version="2.9.0" targetFramework="net472" />
  <package id="Microsoft.ApplicationInsights.Web" version="2.9.0" targetFramework="net472" />
  <package id="Microsoft.ApplicationInsights.WindowsServer" version="2.9.0" targetFramework="net472" />
  <package id="Microsoft.ApplicationInsights.WindowsServer.TelemetryChannel" version="2.9.0" targetFramework="net472" />
  <package id="Microsoft.AspNet.TelemetryCorrelation" version="1.0.5" targetFramework="net472" />
  <package id="Microsoft.CodeDom.Providers.DotNetCompilerPlatform" version="2.0.1" targetFramework="net472" />
  <package id="Microsoft.Net.Compilers" version="2.10.0" targetFramework="net472" developmentDependency="true" />
  <package id="Newtonsoft.Json" version="12.0.2" targetFramework="net472" />
  <package id="System.Collections.Concurrent" version="4.3.0" targetFramework="net472" />
  <package id="System.ComponentModel.Annotations" version="4.5.0" targetFramework="net472" />
  <package id="System.ComponentModel.Primitives" version="4.3.0" targetFramework="net472" />
  <package id="System.Diagnostics.DiagnosticSource" version="4.5.0" targetFramework="net472" />
  <package id="System.ValueTuple" version="4.4.0" targetFramework="net472" />
  <package id="YamlDotNet" version="6.0.0" targetFramework="net472" />
  <package id="YamlDotNet.Signed" version="6.0.0" targetFramework="net472" />
</packages>
```

More details about Server API Library Installation at [Server API Library Installation](https://github.com/CSOIreland/Server-API-Library/wiki/Server-API-Library-Installation).