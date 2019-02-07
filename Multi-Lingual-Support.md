# Summary
PxStat may be extended to cater for languages other than English but may also be adapted to use multiple languages in the same implementation. Language support is a necessary feature of the following aspects of the application:
* Versions of the same Matrix in other languages
* Product and Subject names in multiple language versions
* Efficient searching using multiple language search terms

### Prerequisites
Languages are managed via PxStat.System.Settings.Language_API. All languages used in the application must be defined in the database. Note the following:
* Languages are identified by their ISO Code (LngIsoCode in the application). For details see https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes . 
* The ISO code must consist of 2 characters and _must_ correspond to a valid ISO_639-1 code.
* A PxStat implementation must define a default language. This is defined in Static.Config under APP_DEFAULT_LANGUAGE.

### Matrix
