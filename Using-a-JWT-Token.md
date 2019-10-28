An alternative to using your public key is to use a JWT token that is produced using your public or private key. You should __never__ distribute your private key to the client as it possesses a serious security risk. However, when properly secured on your own server, this private key can be used to produce a [JSON Web Token](https://auth0.com/docs/jwt)(JWT) that can be used for secure operations. 

## How
Revops.io has provided a secure endpoint, `https://vault.revops.io/token`. Your request header should look like this: 
```
headers: {
  'Authorization': 'Bearer ' + key, // public or private key
  'Accept': 'application/json',
  'Content-Type': 'application/json;charset=UTF-8'
}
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

When setting up your authentication server we recommend using environment variables for the public or private key as in the example server in this repo but the important thing is that we use a key to produce a token and only ever send the token to the client. 

### Defining a getToken() callback
When possible we recommend passing the ability to request a token through a callback. Revops.js knows how and when to authenticate but needs to know how to communicate with your secured server.

An alternative to providing the access token to the component directly is to provide a getToken() callback to the component instead. This allows revops.js to better control the token flow and is required when the scope of the token may change. 

# What
- two types of auth 
- the public key is ok 
- JWT is crucial for certain workflows in revops.js 


# Why
- public keys are sent to the client - insecure
- tokens are sent to the client but are single limited in scope and durations


# How
- make a request to `https://vault.revops.io/token?accountId=*` or `https://vault.revops.io/token?accountId=your_account_id` The accountId is the external identifier that your organization provides 
- get the token programmatically and pass it as an accessToken property to the revops.js components
  - this workflow does not currently support the editing of instruments
  - when the callback is not provided it does not have the ability to request a new token
- provide revops.js a callback that retrieves the token
  - this workflow is required when editing an existing instrument in RevOps 
- this callback must take one parameter and return a JSON object with a `token` key and the token as its value. 

