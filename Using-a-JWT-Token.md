An alternative to using your public key is to use a [JSON Web Token](https://auth0.com/docs/jwt)(JWT) that is produced using your public or private key. 

## Getting a JWT 
Revops.io has provided a secure endpoint, `https://vault.revops.io/token`.
```
$> curl 'https://vault.revops.io/token?accountId=*' \
        -H 'Authorization: Bearer pk_sandbox_6c2af85209974a3091741c41eaac67d1' \
        -H 'Content-type: application/json'
```


When performed correctly you will receive a JSON object that looks like this: 
``` JSON
{ 
  "access_token": "(a base64 JWT encoding)",
  "scope":"accounts:list:put accounts:list:post",
  "expires_in": 86400,
  "token_type": "Bearer"
}
``` 

