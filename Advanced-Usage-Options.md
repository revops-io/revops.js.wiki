Additional controls are available for controlling the behavior of revops-js. 

**Example**
To use the `sandbox` mode for integrations like Plaid, set a publicKey and apiOptions to sandbox.
```jsx
<PaymentMethod
  publicKey="pk_sandbox_xxxxxxxxxxxxxxxxxxxxxxxxx"
  apiOptions={{
    env: 'sandbox',
  }}
/>
```

### API Configuration Options `apiOptions={{ }}`

| Prop     |      type      |  Description |  
|------------------|:--------------:|-------------:|
| name    | PropTypes.string | RevOps environment name. Options are `sandbox`, `production`. |
| plaidEnvironment    | PropTypes.string | Options are `sandbox`, `development`, and `production`. See [Plaid environments overview](https://support.plaid.com/hc/en-us/articles/360010407233-Plaid-environments-overview). |
| loggingLevel | PropTypes.oneOf(['error', 'warning', 'log']) | See [Logging Levels](https://github.com/revops-io/revops.js#logging-levels)