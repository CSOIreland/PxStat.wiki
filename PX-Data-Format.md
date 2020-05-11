[Home](Home) / [Px Data Format](PX-Data-Format) 

### PX Data Format


This document outlines the format of the PX file with specific reference to how it interacts with the PxStat application.

## Links:
[Full Px file format definition](https://www.scb.se/globalassets/vara-tjanster/px-programmen/px-file_format_specification_2013.pdf).
Please note that while PxStat requires the same mandatory fields as the standard, there are some additional requirments and restrictions as outlined in the table below.

[Row Major order definition](https://en.wikipedia.org/wiki/Row-_and_column-major_order)


## PX Format as required by the PxStat application:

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
|`DESCRIPTION` |N || The description the dataset|  Yes | "Structural business statistics by NACE Rev 2 Sector"|
|`TITLE` |Y || The title of the dataset| Yes | "Population per Member of Dáil Éireann and Percentage Change 2011 to 2016"|
|`CONTENTS` |Y || The contents of the dataset| Yes |"Persons on the Live Register"|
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
|`REFPERIOD` |N || Additional data for periods. Not interpreted by PxStat|  Yes | |
|`BASEPERIOD` | N || Additional data for periods|  Yes | Not interpreted by PxStat | |
|`SOURCE` |Y || The copyright source of the data. Required by PxStat|  Yes |  "Central Statistics Office, Ireland"|
|`NOTEX` | N|| Notes to describe the dataset. Can be multiple lines. Each line no more than 256 chars| Yes| |
|`PRECISION` | N || The number of decimal places applied specifically to each statistic|Yes | PRECISION("STATISTIC","Growth rate")=2;|
|`DATA` | Y || The data point values in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) of the dimensions. Defaulted to ".." when no data is suppplied. The value ".." is configurable in PxStat|  No | |

## Allowed TIMEVAL values:

| Name |  Usage|
| :--- | :--- | 
"TLIST(A1)" | Use for annual|
"TLIST(H1)" | Use for half-yearly|
"TLIST(Q1)" | Use for quarterly|
"TLIST(M1)" | Use for monthly|
"TLIST(W1)" | Use for weekly|
