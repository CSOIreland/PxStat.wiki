[Home](Home) / [Developer](Developer) / [Data Formats](Data-Formats)

### Data Formats used to develop the application:
* `JSON-Stat`
*  `CSV`
*  `PX`
*  `RDF` (work in progress)
*  `JSON`
*  `JSON-RPC`
*  `GeoJSON`

### JSON-stat

The JSON-stat format is a simple lightweight JSON format best suited for data visualization, mobile
apps or open data initiatives, that has been designed for all kinds of disseminators. 

* For further information see: [JSON-stat](https://json-stat.org)  
* JSON-stat Viewer: [JSON-stat View](https://json-stat.org/format/viewer/)  
* JSON-stat Explorer: [JSON-stat Explorer](href="http://json.parser.online.fr/)
* The JSON-stat Javascript Toolkit (JJT): [The JSON-stat Javascript Toolkit (JJT)](https://github.com/badosa/JSON-stat)
* JSON-stat Example: [JSON-stat Example](https://json-stat.org/samples/oecd.json)    

### CSV  
CSV (Comma Separated Values) is a simple file format used to store tabular data, such as a spreadsheet
    or database.   

 * For further information see: [Wiki Comma-separated values](https://en.wikipedia.org/wiki/Comma-separated_values)

### PX   
PX is a plain file format for statistical files used by a large number of organisation and members of the **PcAxis** community.
The latest version is (PX 2013)[px-file_format_specification_2013.pdf](https://github.com/CSOIreland/PxStat/files/3475849/px-file_format_specification_2013.pdf)

Please note that while PxStat follows the same mandatory requirements set in the PX format, there are some additional requirements and restrictions as outlined below.
 <details>
<summary>Requirements</summary>

 
| Name |  Required| Default Value| Description | Language Specific | Example |
| :--- | :--- | :--- | :--- |  :--- | :--- | 
|`CHARSET` | N || The character set used in the file|  No |"UTF-8"|
|`AXIS-VERSION` | Y || The version of PX|  No |"2013" |
|`LANGUAGE` | N |"en" (configurable)| The main language of the file|  No |"en" |
|`LANGUAGES` | N || All languages used in the file. Required if more than one language is used|  No |"en","ga" |
|`CREATION-DATE` | Y || The date/time the PX file was created. Use YYYYMMDD HH:mm|  No |"20200406 10:00"|
|`MATRIX` | Y || The code to identify the dataset|  No |"HPM08"|
|`DECIMALS` | Y || The default number of decimals points for the data. This can be overridden for any dimension by setting the individual PRECISION value for the dimension|  No | 2 |
|`OFFICIAL-STATISTICS` |N |"NO"| Indicates if the dataset contains official statistics|  No |"YES" or "NO"|
|`SUBJECT-AREA` | Y || The Product Name of the dataset|  Yes| "Retail Sales - Monthly Series" |
|`SUBJECT-CODE` | Y || The Product Code of the dataset|  No | "RSMS"|
|`CONTENTS` |Y || The Title of the dataset| Yes |"Retail Sales Index (NACE Rev 2)"|
|`TITLE` |Y || The Title of the dataset including the list of Classifications and Time series| Yes | "Retail Sales Index (NACE Rev 2) - NACE Group, Month"|
|`UNITS` |Y || The default unit of measurement for the data. Also set for each statistic dimension at a dimension level. A configurable value is used as a default (currently "-")| Yes | "Number"|
|`STUB` | Y || The list of dimensions that make up the Y axis in the DATA array |  Yes |  "Month","Region"|
|`HEADING` | Y || The list of dimensions that make up the X axis in the DATA array|  Yes| "Age Group"|
|`CONTVARIABLE` | N || The code to used to identify the set of statistics. The name of the individual statistic is taken from Contents if not set.| Yes| "Statistic"|
|`MAP` | N || Mapping data associated with a dimension. This is a url with an absolute reference.| Yes| MAP("Region")="https://cdn.cso.ie/client/2.0.0/map/en/ie_nuts2.json";|
|`CODES` | N ||Multiple entries. The code of each dimension and of each item in that dimension |  Yes|  CODES("Sex")="-","1","2";|
|`VALUES` | Y ||The value of each dimension and of each item in that dimension|  Yes|  VALUES("Sex")="Both sexes","Male","Female";|
|`TIMEVAL` | N || The code to identify the time dimension and each item|Yes | TIMEVAL("TLIST(A1)")=TLIST(A1),"2017","2018"; See below for allowed values.|
|`DOMAIN` | N || The codes for the classifications| Yes| DOMAIN("Region")="C02196V04140";|
|`UNITS` | N || The units for a specific dimension|Yes |  UNITS("Exports")="Millions";|
|`SOURCE` |Y || The copyright source of the data. Required by PxStat|  Yes |  "Central Statistics Office, Ireland"|
|`NOTEX` | N|| Notes to describe the dataset. Can be multiple lines. Each line no more than 256 chars| Yes| |
|`PRECISION` | N || The number of decimal places applied specifically to each statistic|Yes | PRECISION("STATISTIC","Growth rate")=2;|
|`DATA` | Y || The data point values in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) of the dimensions. Defaulted to ".." when no data is suppplied. The value ".." is configurable in PxStat|  No | |

#### Allowed `TIMEVAL` values:

| Name |  Usage|
| :--- | :--- | 
"TLIST(A1)" | Use for annual|
"TLIST(H1)" | Use for half-yearly|
"TLIST(Q1)" | Use for quarterly|
"TLIST(M1)" | Use for monthly|
"TLIST(W1)" | Use for weekly|
"TLIST(D1)" | Use for daily|
 </details>


### RDF (work in progress)   

    The Resource Description Framework (RDF) is a family of World Wide Web Consortium (W3C) specifications originally designed as a metadata data model. It has come to be used as a general method for conceptual description or
    modeling of information that is implemented in web resources, using a variety of syntax notations and data serialization formats. It is also used in knowledge management applications.
    RDF was adopted as a W3C recommendation in 1999. The RDF 1.0 specification was published in 2004, the RDF 1.1 specification in 2014
  

 * The RDF Data Cube Vocabulary: [The RDF Data Cube Vocabulary](https://www.w3.org/TR/vocab-data-cube/)  
 * The RDF W3C: [The RDF W3C](https://www.w3.org/RDF/) 
 * The RDF Wiki: [The RDF Wiki](https://en.wikipedia.org/wiki/Resource_Description_Framework)  

### JSON   
JSON (JavaScript Object Notation) is a lightweight data-interchange format. It is based on a subset of the JavaScript Programming Language,
    Standard ECMA-262 3rd Edition - December 1999. JSON is a text format that is completely language independent but uses conventions that are familiar to programmers of the C-family of languages, including C, C++, C#, Java,
    JavaScript, Perl, Python, and many others.   

 * JSON: [JSON](http://www.json.org/)
 * JSON Wiki: [JSON Wiki](https://en.wikipedia.org/wiki/JSON)  

### JSON-RPC   
JSON-RPC is a stateless, light-weight remote procedure call (RPC) protocol encoded in JSON. It is a very simple protocol (and very similar to XML-RPC), defining only a few data
    types
    and commands. JSON-RPC allows for notifications (data sent to the server that does not require a response) and for multiple calls to be sent to the server which may be answered out of order  

 * JSON-RPC: [JSON-RPC](https://www.jsonrpc.org/)  
 * JSON-RPC 2.0 Specification: [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification) 
 * JSON-RPC Wiki: [JSON-RPC Wiki](https://en.wikipedia.org/wiki/JSON-RPC)  

### GeoJSON   
GeoJSON is an open standard format designed for representing simple geographical features, along with their non-spatial attributes. It is based on JSON, the JavaScript Object Notation.
    The features include points (addresses and locations), line strings (streets, highways and boundaries), polygons (countries, provinces, tracts of land), and multi-part collections of these types  

 * GeoJSON: [GeoJSON](https://geojson.org/) 
 * GeoJSON Wiki: [GeoJSON Wiki](https://en.wikipedia.org/wiki/GeoJSON) 
