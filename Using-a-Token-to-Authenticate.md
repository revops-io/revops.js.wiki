RevOps also supports a token-based authentication workflow using your public or secret key. See [Using a JSON Web Token](https://github.com/revops-io/revops.js/wiki/Using-a-JSON-Web-Token) for more details. 

``` jsx
// this function should return a token or false
getToken = async () => {
  token = await callToYourServer()
  return token
}

<RevOpsAuth
  getToken={this.getToken}
  account={{
    accountId: "100000-3", 
    email: "example@email.com",
  }}>
  <PaymentMethod
    methods={['credit-card', 'ach', 'plaid']}
    onComplete={(accountObject) => {
      this.setState({ success: true, accountObject })
    }}
    onValidationError={this.onValidationError}
    onError={this.onError}
    saveRef={this.saveRef}
  />
</RevOpsAuth>
```