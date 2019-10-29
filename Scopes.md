When you [request a JSON Web Token (JWT)](https://github.com/revops-io/revops.js/wiki/Using-a-JSON-Web-Token) from RevOps, the type of API key you use will determine the `scopes` included in the access token.  Requesting a JWT using a public key returns fewer scopes than one requested with a secret key.

| API Key | Prefix | Description |
| -- | -- | -- |
| Public Key | pk | JWT scopes limited to creating new accounts |
| Secret Key | sk | Secret API Keys should only be used in secure environments and not exposed to end users. A JWT generated with this key includes additional scopes for updating instruments | 

__Public Key token scopes:__
```
accounts:list:put accounts:list:post
```

| Scope | Description |
| -- | -- |
| [`accounts:list:put`](https://www.revops.io/docs/rest-api/accounts#accounts-instance-put) | Create and verify payable accounts in RevOps |
| [`accounts:list:post`](https://www.revops.io/docs/rest-api/accounts#accounts-instance-post) | Update accounts in RevOps |


__Secret Key token scopes:__ 
```
accounts:list:put accounts:list:post
accounts:instance:post accounts:instance:get accounts:instance:delete 
instruments:list:get instruments:list:post 
instruments:instance:post instruments:instance:put instruments:instance:delete instruments:instance:get
```

| Scope | Description |
| -- | -- |
| [`accounts:list:put`](https://www.revops.io/docs/rest-api/accounts#accounts-instance-put) | Create and verify payable accounts in RevOps |
| [`accounts:list:post`](https://www.revops.io/docs/rest-api/accounts#accounts-instance-post) | Update accounts in RevOps |
| [`accounts:instance:post`](https://www.revops.io/docs/rest-api/accounts#accounts-instance-post) |  Update accounts in RevOps | 
| [`accounts:instance:get`](https://www.revops.io/docs/rest-api/accounts#accounts-instance-get) | Retrieve an existing account |
| [`accounts:instance:delete`](https://www.revops.io/docs/rest-api/accounts#accounts-instance-delete) | Deprovision an account and update its status |
| [`instruments:list:get`](https://www.revops.io/docs/rest-api/instruments#instruments-list-get) | Return a list of instruments for an account | 
| [`instruments:list:post`](https://www.revops.io/docs/rest-api/instruments#instruments-list-post) | Create a new instrument for an account |
| [`instruments:instance:post`](https://www.revops.io/docs/rest-api/instruments#instruments-instance-post) | Update an existing instrument |
| [`instruments:instance:put`](https://www.revops.io/docs/rest-api/instruments#instruments-instance-put) | Creates and verifies a payment instrument |
| [`instruments:instance:delete`](https://www.revops.io/docs/rest-api/instruments#instruments-instance-delete) | Deactivate an instrument | 
| [`instruments:instance:get`](https://www.revops.io/docs/rest-api/instruments#instruments-instance-get) | Retrieve an existing instrument

