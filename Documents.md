All Trademarks are saved into documents that are grouped into collections (ex: the UK collection only contains UK documents/trademarks). A collection contains zero or more documents. If you are familiar with relational database management systems (RDBMS) then it is safe to compare collections to tables and documents to rows.

## Get one document from a collection

To do so you need make a GET request with the collection name and document id:

```
Endpoint: http://inventa.com/_db/discovery/_api/document/{collection_name}/{document_id}
```


```shell
shell> curl --header 'accept: application/json' --dump - http://inventa.com/_db/discovery/_api/document/AO/1221191585174",

HTTP/1.1 OK
content-type: application/json; charset=utf-8
etag: "_X1nZXoW--B"
x-content-type-options: nosniff

{ 
  "_key" : "104299", 
  "_id" : "products/104299", 
  "_rev" : "_X1nZXoW--B", 
  "Name" : "Inventa International",
  "JurisdictionIso": "AO"
  ...
}
```
## Get All documents from a collection

There are several ways you can do this. The most performant way is to create a cursor.
The cursor allows you to get the documents in batches.

### Create a cursor
To do so you need to make a POST request to "http://inventa.com/_db/omni/_api/cursor" with the following body:

```json
{ 
  "query" : "FOR docs IN {collection_name} RETURN docs",
  "batchSize" : 10,
  "count" : true, 
  "options" : { 
    "fullCount" : true 
  } 
}
```
**__Note: replace {collection_name} with a valid name ex: PT or AO, etc.__**


A JSON object with these properties is required as payload:

* **count (required)**: indicates whether the number of documents in the result set should be returned in
the “count” attribute of the result.
Calculating the “count” attribute might have a performance impact for some queries
in the future so this option is turned off by default, and “count”
is only returned when requested.
* **batchSize (required)**: maximum number of result documents to be transferred from
the server to the client in one roundtrip. If this attribute is
not set, a server-controlled default value will be used. A batchSize value of
0 is disallowed.
* **cache**: flag to determine whether the AQL query results cache
shall be used. If set to false, then any query cache lookup will be skipped
for the query. If set to true, it will lead to the query cache being checked
for the query if the query cache mode is either on or demand.
* **ttl**: The time-to-live for the cursor (in seconds). The cursor will be
removed on the server automatically after the specified amount of time. This
is useful to ensure garbage collection of cursors that are not fully fetched
by clients. If not set, a server-defined value will be used.
* **query (required)**: contains the query string to be executed
* **bindVars** (object): key/value pairs representing the bind parameters.
* **options**:
  * **failOnWarning**: When set to true, the query will throw an exception and abort instead of producing
a warning. This option should be used during development to catch potential issues
early. When the attribute is set to false, warnings will not be propagated to
exceptions and will be returned with the query result.
automatically. Honored by the RocksDB storage engine only.
  * **fullCount**: if set to true and the query contains a LIMIT clause, then the
result will have an extra attribute with the sub-attributes stats
and fullCount, { ... , "extra": { "stats": { "fullCount": 123 } } }.
The fullCount attribute will contain the number of documents in the result before the
last top-level LIMIT in the query was applied. It can be used to count the number of
documents that match certain filter criteria, but only return a subset of them, in one go.
It is thus similar to MySQL’s SQL_CALC_FOUND_ROWS hint. Note that setting the option
will disable a few LIMIT optimizations and may lead to more documents being processed,
and thus make queries run longer. Note that the fullCount attribute may only
be present in the result if the query has a top-level LIMIT clause and the LIMIT
clause is actually used in the query.

If all goes as expected you should receive the following payload:
```json
{ 
  "result" : [ 
    { 
      "_key" : "104299", 
      "_id" : "products/104299", 
      "_rev" : "_X1nZXoW--B", 
      "Name" : "Inventa International",
      "JurisdictionIso": "AO",
     ...
    }, 
    { 
      "_key" : "104299", 
      "_id" : "products/104299", 
      "_rev" : "_X1nZXoW--B", 
      "Name" : "Inventa International",
      "JurisdictionIso": "AO",
     ...
    } 
  ], 
  "hasMore" : true, 
  "count" : 2, 
  "cached" : false, 
  "extra" : { 
    "stats" : { 
      "writesExecuted" : 0, 
      "writesIgnored" : 0, 
      "scannedFull" : 2, 
      "scannedIndex" : 0, 
      "filtered" : 0, 
      "httpRequests" : 0, 
      "executionTime" : 0.00011396408081054688 
    }, 
    "warnings" : [ ] 
  }, 
  "error" : false, 
  "code" : 201 
}
```

* **__id__**: the cursor-identifier
* **__result__**: a list of documents for the current batch
* **__hasMore__**: false if this was the last batch
* **__count__**: if present the total number of elements

### Continue getting data from cursor

After creating the cursor, to continue fetching documents from it you need to make a PUT request to "http://inventa.com/_db/omni/_api/cursor/{cursor_id}" (the cursor_id can be found in the response body from the previous request as shown above).

**__Note that even if hasMore returns true, the next call might
still return no documents. If, however, hasMore is false, then
the cursor is exhausted. Once the hasMore attribute has a value of
false, the client can stop.__**

#AQL

The following query is written in AQL a SQL like language. This query will return all documents in a given collection
```
"FOR p IN {collection_name} RETURN p" //replace {collection_name} with a valid name ex: PT or AO, etc.
```
