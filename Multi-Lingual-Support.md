# Summary
PxStat may be extended to cater for languages other than English but may also be adapted to use multiple languages in the same implementation. Language support is a necessary feature of the following aspects of the application:
* Versions of the same Matrix in other languages
* Product and Subject names in multiple language versions
* Efficient searching using multiple language search terms
* Navigation terms in multiple language versions

### Prerequisites
Languages are managed via PxStat.System.Settings.Language_API. All languages used in the application must be defined in the database. Note the following:
* Languages are identified by their ISO Code (LngIsoCode in the application). For details see https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes . 
* The ISO code must consist of 2 characters and _must_ correspond to a valid ISO_639-1 code.
* A PxStat implementation must define a default language. This is defined in Static.Config under APP_DEFAULT_LANGUAGE.

### Matrix
A .px file contains a definition for language. Provided the language has already been set up in the system, the uploaded matrix will contain a language attribute. It is therefore possible to upload multiple language versions of the same .px file.

### Products
Products are managed via PxStat.System.Navigation.Product_API. When a Product is created, it is defined in the default language. However alternative language versions can be created via the Update method. Once the alternatives are created, it is possible to specify which language version we want in the Read action. If a version exists in the requested language, this will be returned, if it doesn't exist then the default language version will be returned.

### Subjects
Subjects are managed via PxStat.System.Navigation.Subject_API. Similarly to Products, Subjects are initially defined in the default language but alternative language versions can be created via the Update method. Once the alternatives are created, it is possible to specify which language version we want in the Read action. If a version exists in the requested language, this will be returned, if it doesn't exist then the default language version will be returned.

### Keyword Search
