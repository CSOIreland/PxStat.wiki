[Home](Home) / [Px Data Format](PX-Data-Format) 

### PX Data Format


This document outlines the format of the PX file with specific reference to how it may be constructed using the PxStat Build module

## Links:
[Full Px file format definition](https://www.scb.se/globalassets/vara-tjanster/px-programmen/px-file_format_specification_2013.pdf)

[Row Major order definition](https://en.wikipedia.org/wiki/Row-_and_column-major_order)

## PX Format with reference to PxStat Build module:

| Name |  Required| Default Value| Description | Repeats for each Language | PX Build Requirement| Example |
| :--- | :--- | :--- | :--- |  :--- | :--- | :--- | 
|`CHARSET` | Y |ANSI| The character set used in the file|  No |  None| |
|`AXIS-VERSION` | Y |2013 | The version of PX|  No |  None| |
|`LANGUAGE` | Y |en| The main language of the file|  No | No requirement for user. This is configured in the system| |
|`LANGUAGES` | N || All languages used in the file|  No | Required only if more than one language is used in the file. The user must setup a version of the metadata for each language | "en","ga" |
|`CREATION-DATE` | Y |[current date]| The date the PX file was created|  No |  Set by the PX Build module|"20200406 10:00"|
|`MATRIX` | Y |None| The code to identify the dataset|  No | Set by the user| "HPM08"|
|`DECIMALS` | Y |None | The default number of decimals points for the data. This can be overridden for any dimension by setting the individual PRECISION value for the dimension|  No |  Set by user| 2 |
|`OFFICIAL-STATISTICS` | "NO" || Indicates if the dataset contains official statistics|  No | Set by the user|"YES" or "NO"|
|`SUBJECT-AREA` | Y |n/a| The Subject Area of the dataset|  No | Default value is set. This value is only chosen at upload time| |
|`SUBJECT-CODE` | Y |NA| The Subject Code of the dataset|  No | Default value is set. This value is only chosen at upload time| |
|`DESCRIPTION` |N |None| The description the dataset|  Yes | Set by the user| "Structural business statistics by NACE Rev 2 Sector"|
|`TITLE` |Y |None| The title of the dataset| Yes | Set by the user| "Population per Member of Dáil Éireann and Percentage Change 2011 to 2016"|
|`CONTENTS` |Y |None| The contents of the dataset| Yes |Derived from the matrix title| "Persons on the Live Register (Number)"|
|`UNITS` |Y |None| The default unit of measurement for the data. Also set for each statistic dimension at a dimension level| Yes |Set by the user for each statistic| "Number"|
|`STUB` | Y |None| The list of dimensions that make up the Y axis in the DATA array |  Yes | Not interpreted by PxStat. Required by other applications| "Month","Region"|
|`HEADING` | Y |None| The list of dimensions that make up the X axis in the DATA array|  Yes| Not interpreted by PxStat. Required by other applications| "Age Group"|
|`CONTVARIABLE` | N |None| The code to used to identify the set of statistics. Title used if this is not set|  Yes| Always set by PxStat Build| "Statistic"|
|`MAP` | N |None| Mapping data associated with a dimension| Yes| Set by the user| MAP("Region")="https://cdn.cso.ie/client/2.0.0/map/en/ie_nuts2.json";|
|`CODES` | N |None|Multiple entries. The code of each dimension and of each item in that dimension |  Yes| Set by the user| CODES("Sex")="-","1","2";|
|`VALUES` | Y |None|The value of each dimension and of each item in that dimension|  Yes| Set by the user| VALUES("Sex")="Both sexes","Male","Female";|
|`TIMEVAL` | N |None| The code to identify the time dimension and each item|Yes | Chosen by the user| TIMEVAL("TLIST(A1)")=TLIST(A1),"2017","2018";|
|`DOMAIN` | N |None| The codes for the classifications| Yes| Set by the user|DOMAIN("Region")="C02196V04140";|
|`UNITS` | N |None| The units for a specific dimension|Yes | Set by the user| UNITS("Exports")="Millions";|
|`REFPERIOD` |N |None| Additional data for periods|  Yes | Not interpreted by PxStat|  |
|`BASEPERIOD` | N |None| Additional data for periods|  Yes | Not interpreted by PxStat | |
|`SOURCE` | N |None| The copyright source of the data|  Yes | Required by PxStat| "Central Statistics Office, Ireland"|
|`NOTEX` | N|None| Notes to describe the dataset| Yes| Can be multiple lines. Each line no more than 256 chars| |
|`PRECISION` | N |None| The number of decimal places applied specifically to each statistic|Yes | Set by the user| PRECISION("STATISTIC","Growth rate")=2;|
|`DATA` | Y |None| The data point values in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) of the dimensions|  No | Defaulted to ".." when no data is suppplied||
