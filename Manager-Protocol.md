# Intro
This document describes wire protocol between management node and cryptocurrency adapter node.
Protocol is HTTP/REST based. No authentication or authorization implemented as these function are left for reverse proxy, behind which adapter should be deployed.

All amounts are represented in smallest possible unit as 64bit integers, for instance number of Satoshis for BitCoin.

# Currency codes
* BTC
* LTC
* ETH
* DASH
* ERC20-BXM

# Error codes
Management node should respond with well-known HTTP error codes. The following code subset is recommended:
* `200 OK` if previously existing data is successfully retrieved;
* `201 Created` if some entity has being created;
* `400 Bad Request` is request is malformed, for example body contains invalid JSON;
* `402 Payment Required`;
* `403 Forbidden` if private key is invalid;
* `405 Method Not Allowed` is HTTP method is not allowed;
* `500 Internal Server Error`;

# REST end-points
## /\<cryptocurrency-code\>/meta
### GET
#### Overview

Returns information about adapter.

#### Request
```HTTP
GET /<cryptocurrency-code>/meta HTTP/1.1
```
#### Response
```HTTP
HTTP/1.1 200 OK
Content-Type: application/json

{
    "data": {
        "status": {
            "last-block-number": 87239,
            "last-block-id": "0x98239856095565fe8a346fa0277bffde9c0edbbf",
            "last-block-timestamp": 1523023116,
        }
    }
}
```
## /\<cryptocurrency-code\>/addresses
### GET
#### Overview

Returns list of addresses known for this adapter.

#### Request
```HTTP
GET /<cryptocurrency-code>/addresses HTTP/1.1
```
#### Response
```HTTP
HTTP/1.1 200 OK
Content-Type: application/json

{
    "data": {
        "addresses": [
            { "id": "0x45555629aabfea138ead1c1e5f2ac3cce2add830" },
            { "id": "0xefd14548e5f1b1b3d7199e033b41adfdc722f416" },
            { "id": "0x0681d8db095565fe8a346fa0277bffde9c0edbbf" }
        ]
    }
}
```
### POST
#### Overview

Creates new address

#### Request
```HTTP
POST /<cryptocurrency-code>/addresses HTTP/1.1
Content-Type: application/json
```
#### Response
```HTTP
HTTP/1.1 201 OK
Content-Type: application/json
Location: /<cryptocurrency-code>/addresses/0x45555629aabfea138ead1c1e5f2ac3cce2add830

{
    "data": {
        "id": "0x45555629aabfea138ead1c1e5f2ac3cce2add830",
        "private-key": "<...>",
        "timestamp": 1523023716,
        "currencies": [
            "ETH",
            "ERC20/.*"
        ]
    }
}
```

## /\<cryptocurrency-code\>/addresses/\<address\>
### GET
#### Overview

Returns information about address known for this adapter.

#### Request
```HTTP
GET /<cryptocurrency-code>/addresses/0x8b84747d97c6d35512f295d2b194aca37f7f964c HTTP/1.1
```
#### Response
```HTTP
HTTP/1.1 200 OK
Content-Type: application/json

{
    "data": {
        "id": "0x8b84747d97c6d35512f295d2b194aca37f7f964c",
        "private-key": "<...>",
        "currencies": [
            "ETH",
            "ERC20/.*"
        ]
    }
}
```
## /\<cryptocurrency-code\>/transactions
### POST
#### Overview

Creates new transaction

#### Request
```HTTP
POST /<cryptocurrency-code>/transactions HTTP/1.1
Content-Type: application/json

{
    "sources": [
        {
            "address": { "id": "0x8b84747d97c6d35512f295d2b194aca37f7f964c", "private-key": "<...>", "timestamp": 1523023716 },
            "amount": 1000000
        },
        {
            "address": { "id": "0x45555629aabfea138ead1c1e5f2ac3cce2add830", "private-key": "<...>", "timestamp": 1523023716 },
            "amount": 2000000
        },
    ],
    "destination": {
        "address": { "id": "0x0681d8db095565fe8a346fa0277bffde9c0edbbf" },
        "amount": 2500000
    },
    "remainder": {
        "address": { "id": "0xefd14548e5f1b1b3d7199e033b41adfdc722f416" }
    },
    "fee-per-item": 10000
}
```
#### Response
```HTTP
HTTP/1.1 201 OK
Content-Type: application/json
Location: /<cryptocurrency-code>/transactions/0xf9aa61a604cb331066ba2387efc52e924c3d1c88398a52a0cd164f1763346d11

{
    "data": {
        "transaction": {
            "id": "0xf9aa61a604cb331066ba2387efc52e924c3d1c88398a52a0cd164f1763346d11"
        }
    }
}
```

```HTTP
HTTP/1.1 402 Payment Required
Content-Type: application/json

{
    "errors": [
        { "0x8b84747d97c6d35512f295d2b194aca37f7f964c": "insufficient funds" }
    ]
}
```
