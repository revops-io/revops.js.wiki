## Logging Levels
By default, revops-js will not output to the console but we offer three different to control the messages that will be outputted. These values are set in the `apiOptions` property that can be passed to the component. 

__Example Usage:__
``` jsx
<RevOpsAuth
  apiOptions={{
    loggingLevel: "error", // "warning" // "log"
  }}
  publicKey={publicKey}
  account={{
    accountId: "100000-3", 
    email: "example@email.com",
  }}>
  <PaymentMethod
    methods={['credit-card', 'ach', 'plaid']}
  />
</RevOpsAuth>

```

__Logging Levels__

| Level | Meaning |
|--------|:--------|
| info | enables all console messages. i.e. console.log, console.warn and console.error |
| warning | enables both console.warn and console.error |
| error | enables only console.error |