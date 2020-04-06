[Home](Home) / [Px Data Format](PX-Data-Format) 

### PX Data Format

## PX Format

This document outlines the format of the PX file with specific reference to how it may be constructed using the PxStat Build module

| Name | Type | Required| Default Value| Description | Repeats for each Language | PX Build Requirement| Example |
| :--- | :--- | :--- | :--- | :--- |  :--- | :--- | :--- | 
|`CHARSET` | String  | Y |ANSI| The character set used in the file|  No |  None| |
|`AXIS-VERSION` | Integer  | Y |2013 | The version of PX|  No |  None| |
|`LANGUAGE` | String  | Y |en| The main language of the file|  No | No requirement for user. This is configured in the system| |
|`LANGUAGES` | String  | N || All languages used in the file|  No | Required only if more than one language is used in the file. The user must setup a version of the metadata for each language | "en","ga" |


