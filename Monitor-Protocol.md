# Intro
This document describes wire protocol between monitor node and cryptocurrency adapter node.
Protocol is HTTP/REST based. No authentication or authorization implemented as these function are left for reverse proxy, behind which adapter should be deployed.

All amounts are represented in smallest possible unit as 64bit integers, for instance number of Satoshis for BitCoin.

# Error codes
Cryptocurrency adapter should respond with well-known HTTP error codes. The following code subset is recommended:
* `200 OK` if previously existing data is successfully retrieved;
* `201 Created` if some entity has being created;
* `400 Bad Request` is request is malformed, for example body contains invalid JSON;
* `402 Payment Required`;
* `403 Forbidden` if private key is invalid;
* `405 Method Not Allowed` is HTTP method is not allowed;
* `500 Internal Server Error`;

# REST end-points
## /\<cryptocurrency-code\>/blocks
### POST
#### Overview

Sends information about new block.

#### Request
```HTTP
POST /<cryptocurrency-code>/blocks HTTP/1.1

{
    "data": {
        "configuration": {
            "version": 1234567890123456
        },
        "blocks": [
            {
                "id": "ABCDEFGH",
                "parent_id": "IJKLMNOP",
                "transactions": [
                    {
                        "id": "RSTUVWXY",
                        "sources": [
                            {
                                "address": {"id": "0x45555629aabfea138ead1c1e5f2ac3cce2add830" },
                                "amount": 746237
                            }
                        ],
                        "destinations": [
                            {
                                "address": {"id": "0x8b84747d97c6d35512f295d2b194aca37f7f964c"},
                                "amount": 746200
                            }
                        ]
                    }
                ]
            }
        ]
    }
}
```
#### Response
```HTTP
HTTP/1.1 200 OK
Content-Type: application/json

{
    "data": {
        "configuration": {
            "version": 2345678901234567,
            "addresses": [
                { "id": "0x45555629aabfea138ead1c1e5f2ac3cce2add830" },
                { "id": "0xefd14548e5f1b1b3d7199e033b41adfdc722f416" },
                { "id": "0x0681d8db095565fe8a346fa0277bffde9c0edbbf" }
            ]
        }
    }
}
```