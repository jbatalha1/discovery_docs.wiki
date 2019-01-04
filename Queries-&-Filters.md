# AQL

AQL is a SQL like language used to query complex data structures.

## Comparison operators
Comparison (or relational) operators compare two operands. They can be used with any input data types, and will return a boolean result value.

The following comparison operators are supported:
```
== equality
!= inequality
< less than
<= less or equal
> greater than
>= greater or equal
IN test if a value is contained in an array
NOT IN test if a value is not contained in an array
LIKE tests if a string value matches a pattern
=~ tests if a string value matches a regular expression
```
The comparison operators accept any data types for the first and second operands. However, IN and NOT IN will only return a meaningful result if their right-hand operand is a string, and LIKE will only execute if both operands are string values. The comparison operators will not perform any implicit type casts if the compared operands have different or non-sensible types.

Some examples for comparison operations in AQL:

```
0 == null                 // false
1 > 0                     // true
true != null              // true
45 <= "yikes!"            // true
65 != "65"                // true
65 == 65                  // true
1.23 > 1.32               // false
1.5 IN [ 2, 3, 1.5 ]      // true
"foo" IN null             // false
42 NOT IN [ 17, 40, 50 ]  // true
"abc" == "abc"            // true
"abc" == "ABC"            // false
"foo" LIKE "f%"           // true
"foo" =~ "^f[o].$"        // true
"foo" !~ "[a-z]+bar$"     // true
```

## Filters:
The FILTER statement can be used to restrict the results to elements that match an arbitrary logical condition.

_check all docs in the collection AO_
```
FOR docs in AO
```
filters for trademarks with a "Name" different than "Inventa International"
```
FILTER doc.Name != "Inventa International"
```
_returns all docs as is (docs.Name will return a array of names. docs.Classes will return only classes, etc)_
```
return docs
```

### Filter by date
When filtering by date, you have 2 types of operation, "day" and "month".\
**_day_**: gives the difference between two dates in days\
**_month_**: gives the difference between two dates in months

Compares the date the document was updated "docs.UpdateDate" and the current date "DATE_NOW()" and checks if the difference between them is bigger than 30 days
```
DATE_DIFF(DATE_ISO8601(docs.UpdateDate), DATE_NOW(), "days", false) <= 30
```

### Working examples

```
//checks if the trademark was updated in the last 30 days

FOR docs in AO 
FILTER DATE_DIFF(DATE_ISO8601(docs.UpdateDate), DATE_NOW(), "days", false) <= 30
RETURN docs

//checks if the trademark was updated in the last 2 months

FOR docs in AO 
FILTER DATE_DIFF(DATE_ISO8601(docs.UpdateDate), DATE_NOW(), "month", false) < 2
RETURN docs
```

### Using cursor

```
shell> curl -X POST --header 'accept: application/json' --data-binary @- --dump - https://vpn.inventa.com:10000/_api/cursor <<EOF
{ 
  "query" : "FOR docs IN AO FILTER DATE_DIFF(DATE_ISO8601(docs.UpdateDate), DATE_NOW(), "days", false) <= 30 RETURN docs", 
  "count" : true, 
  "batchSize" : 50 
}
EOF

HTTP/1.1 Created
content-type: application/json; charset=utf-8
x-content-type-options: nosniff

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
