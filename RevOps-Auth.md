When using more than one revops.js component at a time it can be cumbersome to provide authentication or account information to each component. In this case, we recommend using the `<RevOpsAuth />` component to wrap the other components. It can be used to authenticate all of the children at the same time and passes the access token to the children. Additionally, `RevOpsAuth` will also pass along any properties you provide to its children. This helps eliminate the need to duplicate 

``` jsx
<RevOpsAuth
  getToken={this.getToken}
  account={{
    accountId: "100000-3", 
    email: "example@email.com",
  }}
  onValidationError={this.onValidationError}
  onError={this.onError}
  saveRef={this.saveRef}>
  {
    // collect the primary payment instrument
    this.state.primaryInstrument === true &&
    <PaymentMethod
      instrument={{
        isPrimary: true
      }}
      methods={['credit-card', 'ach', 'plaid']}
      onComplete={(accountObject) => {
        this.setState({ success: true, accountObject })
      }}

    />
  }
  {
    // then collect a backup payment instrument
    this.state.primaryInstrument === false &&
    <PaymentMethod
      isPrimary={false}
      instrument={{
        isPrimary: false
      }}
      methods={['credit-card', 'ach', 'plaid']}
      onComplete={(accountObject) => {
        this.setState({ success: true, accountObject })
      }}
    />
  }
</RevOpsAuth>
```

__Note:__ You are able to override properties for the individual component. This could be useful if you want to retrieve an account-specific token later in the workflow after the initial account creation.
