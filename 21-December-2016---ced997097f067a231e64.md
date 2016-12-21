# 21 December 2016 - ced997097f067a231e64

**Keep in mind that this page is a work in progress, changes are being made constantly.**

## New Strings
* `SEARCH_FOR_EMPTY: "Search"`
* `STILL_INDEXING: "Indexing"`
* `SEARCH_GROUP_HEADER_DATES: "Dates"`

## Updated Strings
|a8870963c250a8cd2093|ced997097f067a231e64|
|---------------------------|------------------------------|
|`SEARCH_STILL_INDEXING: "We are still indexing this server. Try again in a bit"`|`SEARCH_STILL_INDEXING: "Before searching, we need to prepare this server. Give us a moment."`|
|`SEARCH_STILL_INDEXING_HINT: "Still indexing"`|`SEARCH_STILL_INDEXING_HINT: "We have found {count, plural, =0 {no results} one {{count} result} other {{count} results}} so far. This server is still indexing and might take a bit if its large."`|

## Search System
* Various improvements to the search system in regards to indexing and displaying the content on the right side (no results, dates, etc..).
* The search token `IN` now does a check on whether or not the first character is a `#`.
* Personal information in the search results will also now be hidden when streamer mode is enabled and the option used.

## Screenshots of Changes
### Updated `SEARCH_STILL_INDEXING` string
![SEARCH_STILL_INDEXING](http://i.scias.net/585a00b6b5613.png)