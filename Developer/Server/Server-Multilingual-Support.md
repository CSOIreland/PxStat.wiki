[Home](Home) / [Developer](Developer) / Server Tier / [Multilingual Support](Server-Multilingual-Support)

PxStat Application **Server Side Multilingual Support** including required steps to accommodate another language.

### Summary.
PxStat may be extended to cater for languages other than English but may also be adapted to use multiple languages in the same implementation. Language support is a necessary feature of the following aspects of the application:
* Versions of the same Matrix in other languages.
* Product and Subject names in multiple language versions.
* Efficient searching using multiple language search terms.
* Navigation terms in multiple language versions.

### Prerequisites.
Languages are managed via PxStat.System.Settings.Language_API. All languages used in the application must be defined in the database. Note the following:
* Languages are identified by their ISO Code (LngIsoCode in the application). For details see https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes . 
* The ISO code must consist of 2 characters and _must_ correspond to a valid ISO_639-1 code.
* A PxStat implementation must define a default language. This is defined in Static.Config under APP_DEFAULT_LANGUAGE.
* Language specific code is managed by use of language plugins. A language plugin must be written for each language and added to PxStat. The PxStat code does NOT need to be amended to cater for additional languages. For details on how to create a language plugin, please go to .

### Matrix.
A .px file contains a definition for language. Provided the language has already been set up in the system, the uploaded matrix will contain a language attribute. It is therefore possible to upload multiple language versions of the same .px file.

### Products.
Products are managed via PxStat.System.Navigation.Product_API. When a Product is created, it is defined in the default language. However alternative language versions can be created via the Update method. Once the alternatives are created, it is possible to specify which language version we want in the Read action. If a version exists in the requested language, this will be returned, if it doesn't exist then the default language version will be returned.

### Subjects.
Subjects are managed via PxStat.System.Navigation.Subject_API. Similarly to Products, Subjects are initially defined in the default language but alternative language versions can be created via the Update method. Once the alternatives are created, it is possible to specify which language version we want in the Read action. If a version exists in the requested language, this will be returned, if it doesn't exist then the default language version will be returned.

### Navigation.
The PxStat.System.Navigation.Navigation_API.Read method returns a set of Navigation data. If a LngIsoCode of a specific Language is passed then the returned Subject and Product names will be in that language where they are defined - otherwise these are returned in the default language.

### Keyword Search.
The PxStat.System.Navigation.Navigation_API.Search method enables the user to search for Releases using a combination of Keyword search and specific entities related to Releases. 
For Keyword search to work, once either a Release, a Subject or a Product are created/amended we create a set of keywords in order to enable fast search and matching. 

General rules for Keywords:
* Keywords should be the simplest version of a word possible. 
* Keywords can be transformed in order create a simple version. Search terms should then undergo exactly the same process in order to match them with the keywords.
* When searching for Releases we need to state our language preference. 
* Different languages will require very different transformation processes. The complexity of this transformation will depend on the grammar rules of the language, most especially the degree to which nouns are inflected. Therefore, to enable efficient keyword searching, it will be necessary to develop a specific Keyword Extractor for each language. Any new extractor _must_ implement the PxStat.System.Navigation.IKeywordExtractor interface.
* If a Keyword extractor is not defined, then PxStat will use a default version. However the default version treats every version of the search word as a new keyword and thus leads to much less efficient searching.

### Required steps for extending PxStat to accommodate another language.
* Define the Language using the Language_API.
* Assert the default Language using the APP_DEFAULT_LANGUAGE configuration item.
* If the system is to be extended to include non-default languages, update the Product and Subject entities to contain versions of Product and Subject name in the other language.
* Create a PxStat.System.Navigation.Keyword_BSO_Extract_xx (where xx is the ISO code) class for the new language. This must implement PxStat.System.Navigation.IKeywordExtractor. Depending on grammar complexity, it may be necessary to include rule parsers, dictionaries etc. in this class.
* PxStat.System.Navigation.Keyword_BSO_Extract is used as a Factory to return the required Extractor to the application. Therefore it must be amended to accept the new Extractor as per the example below. In this example the new Extractor is called PxStat.System.Navigation.Keyword_BSO_Extract_xx and there are two existing Extractors already in the system (plus the default extractor). It is assumed that you have already created PxStat.System.Navigation.Keyword_BSO_Extract_xx.

switch (lngIsoCode)

            {

                case "en":

                    return new Keyword_BSO_Extract_en(lngIsoCode);

                case "ga":

                    return new Keyword_BSO_Extract_ga(lngIsoCode);

                case "xx": //new code

                    return new Keyword_BSO_Extract_xx(lngIsoCode); //new code

                default:

                    Log.Instance.Warn("Default Keyword extractor chosen for LngIsocode:" + lngIsoCode);

                    return new Keyword_BSO_ExtractGeneric(lngIsoCode);

            }

### Creating the Extractor.
The developer will create the Extractor to match the rules and strategies of the Language in question. However the following properties and functions must be implemented:

**Properties**:
string LngIsoCode, 
CultureInfo cultureInfo 

**Methods**:
**bool IsExcluded(string word)** - Checks if a word is to be excluded from any process.
It may be useful to keep lists of ignored words, e.g. (articles, prepositions, conjunctions etc).

**bool IsDoNotAmend(string word**) - Checks if a word is not to be transformed .

**List<string> ExtractSplitSingular(string readString)** - Extract the singular nominative case (assuming a noun) of each word in a string. When implementing this try to ensure that no word is repeated. For a non-inflected language, e.g. English it suffices to return singulars where the noun is plural. For more highly inflected languages, e.g. Irish, Polish, it will be necessary to return the nominative singular from the inflected form.

**List<string> ExtractSplit(string readString)** - Extract the words without transforming them.

**string Sanitize(string words)** - Remove unwanted characters.