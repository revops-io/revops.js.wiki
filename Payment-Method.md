## Usage

__Create a payment portal to create and manage new customers with a few lines of code.__

```jsx
import React from 'react'

import { PaymentMethod } from 'revops-js'

/* Default stylesheet to configure look and feel */
import "revops-js/themes/defaultStyles.css"


export const App = ({ accountId, publicKey = 'your-public-api-key' }) => (
  <PaymentMethod
    publicKey={publicKey}
    account={{
      accountId: accountId,
      email: 'bugs@bunny.com',
    }}
  />
)

export default App
```

## Props for `<PaymentMethod />`
__Authorization Properties:__ You must supply at least one way of authorizing the request. These properties may also be supplied to the `<RevOpsAuth />` component and passed down via prop drilling.

| Prop     |      type      |  Description |
|----------|:--------------:|:-------------|
| publicKey | PropTypes.string| RevOps API Public Key. |
| accessToken | PropTypes.string| RevOps API JWT. |
| getToken() | PropTypes.func| A callback method to retrieve a token. __Required__ when editing an Instrument |

| Prop     |      type      |  Description |
|----------|:--------------:|:-------------|
| account |    PropTypes.object   |  Initial account object to. |
| logo | PropTypes.string | URL to your company logo |
| method | PropTypes.oneOf(['ach', 'credit-card', 'plaid']) | Sets the current method of the <PaymentMethod /> |
| methods | PropTypes.arrayOf(PropTypes.oneOf(['ach', 'credit-card', 'plaid'])) | List of supported payment methods.
| saveRef | PropTypes.shape({ current: PropTypes.any }) | Assign a ref to add an external save button. If assigned, it will hide built-in buttons.
| styles | PropTypes.object | Inline CSS Style definition to customize the form.
| apiOptions | PropTypes.object | Optional configuration properties that you can use to override a specific environment, or select a different api environment. Example: `apiOptions={{ env: 'sandbox' }}`. See API Configuration for more info. |
| defaultMethod (dep.) | PropTypes.oneOf(['ach', 'credit-card', 'plaid']) | Replaced by the `method` property|

__Note:__ In the `method` and `defaultMethod` property __"card"__ has been rename to __"credit-card"__. 

## Using Payment Method to Target a RevOps API
| account.email | account.accountId | account.id | instrument.id | Resulting API actions |
|:-:|:-:|:-:|:-:|:--|
|   |    |   |   | __No-op__, not enough information to create an account |
| ✅| ✅|   |   | Creates an account and add instruments using the __Accounts API__  |
| ✅| ✅| ✅|   | Adds an instrument to the account using the __Instrument API__ |
| ✅| ✅| ✅| ✅| Updates the selected payment instrument using the __Instrument API__ |

## Working with Instruments
New in revops-js@1.0.0-beta13 you can also supply payment instrument information to the <PaymentMethod /> component. See more in the official docs, [Instrument API](https://www.revops.io/docs/rest-api/instruments)

``` jsx 
<PaymentMethod
  publicKey={publicKey}
  instrument = {{
    isPrimary: true,
    holderName: "Florence Izote"
  }}
  account = {{
    accountId: "your-account-id",
    email: "fizote@example.com"
  }}
  methods = { ['credit-card', 'ach']}
/>
```
__Tip:__ When testing, we often input the test values for the `holderName`, `cardNumber`, `accountNumber` and `routingNumber`, to avoid having to fill them in every time. 

