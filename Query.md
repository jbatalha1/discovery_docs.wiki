# AQL

AQL is a SQL like language used to query complex data structures.

## Filter data:

_check all docs in the collection AO_
```
FOR docs in AO //
```
filters for trademarks with a "Name" different from "Inventa International"
```
FILTER doc.Name != "Inventa International"
```
_returns all docs as is (docs.Name will return a array of names. docs.Classes will return only classes, etc)_
```
return docs
```
