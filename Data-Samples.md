# Data Samples

_Trademark data is homogeneous across all collections:_

```json
{
  "AbandonmentBulletin": "",
  "AbandonmentDate": "",
  "AgentId": "",
  "ApplicantId": "84e510e5",
  "ApplicationDate": "2006-01-27T00:00:00",
  "ApplicationNumber": "14517",
  "Classes": [
    "7"
  ],
  "ClientId": "",
  "ExpirationDate": "",
  "ExtraRecords": null,
  "GrantingBulletin": "03/2011 (30)",
  "GrantingDate": "2011-07-22T00:00:00",
  "ImageId": "14517.jpg",
  "JurisdictionIso": "AO",
  "Model": "",
  "Name": "HOME STYLISH",
  "Nid": "luso/85068",
  "Nord": "",
  "OppositionRecords": null,
  "Oppositions": null,
  "PriorityRecords": null,
  "ProcessNumber": "",
  "PublicationBulletin": "",
  "PublicationDate": "2006-09-29T00:00:00",
  "PublicationNumber": "03/2006 (15)",
  "PublicationRecords": null,
  "RefusalBulletin": "",
  "RefusalDate": "",
  "Status": "Granted",
  "Type": "TM_WD",
  "EUDEX": 144115188572881180
}
```

## Angola
```shell
shell> curl --header 'accept: application/json' --dump - https://vpn.inventa.com:10000/_db/discovery/_api/document/AO/1221191585174",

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
## Mozambique
```shell
shell> curl --header 'accept: application/json' --dump - https://vpn.inventa.com:10000/_db/discovery/_api/document/MZ/1221191585174",

HTTP/1.1 OK
content-type: application/json; charset=utf-8
etag: "_X1nZXoW--B"
x-content-type-options: nosniff

{ 
  "_key" : "104299", 
  "_id" : "products/104299", 
  "_rev" : "_X1nZXoW--B", 
  "Name" : "Inventa International",
  "JurisdictionIso": "MZ"
  ...
}
```

## Cape Verde
```shell
shell> curl --header 'accept: application/json' --dump - https://vpn.inventa.com:10000/_db/discovery/_api/document/CV/1221191585174",

HTTP/1.1 OK
content-type: application/json; charset=utf-8
etag: "_X1nZXoW--B"
x-content-type-options: nosniff

{ 
  "_key" : "104299", 
  "_id" : "products/104299", 
  "_rev" : "_X1nZXoW--B", 
  "Name" : "Inventa International",
  "JurisdictionIso": "CV"
  ...
}
```

## São Tomé
```shell
shell> curl --header 'accept: application/json' --dump - https://vpn.inventa.com:10000/_db/discovery/_api/document/ST/1221191585174",

HTTP/1.1 OK
content-type: application/json; charset=utf-8
etag: "_X1nZXoW--B"
x-content-type-options: nosniff

{ 
  "_key" : "104299", 
  "_id" : "products/104299", 
  "_rev" : "_X1nZXoW--B", 
  "Name" : "Inventa International",
  "JurisdictionIso": "ST"
  ...
}
```
## Applicant
```shell
shell> curl --header 'accept: application/json' --dump - https://vpn.inventa.com:10000/_db/discovery/_api/document/Applicant/1221191585174",

HTTP/1.1 OK
content-type: application/json; charset=utf-8
etag: "_X1nZXoW--B"
x-content-type-options: nosniff

{ 
  "_key" : "104299", 
  "_id" : "products/104299", 
  "_rev" : "_X1nZXoW--B", 
  "Name" : "Inventa International",
  "JurisdictionIso": "ST",
  "Address": "Alameda dos Oceanos 41k"
  ...
}
```

## Fetching Images
