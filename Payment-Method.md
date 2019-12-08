## Usage

**Create a payment portal to create and manage new customers with a few lines of code.**

```jsx
import React from "react";

import { PaymentMethod } from "revops-js";

/* Default stylesheet to configure look and feel */
import "revops-js/themes/defaultStyles.css";

export const App = ({ accountId, publicKey = "your-public-api-key" }) => (
  <PaymentMethod
    publicKey={publicKey}
    account={{
      accountId: accountId,
      email: "bugs@bunny.com"
    }}
  />
);

export default App;
```

## Props for `<PaymentMethod />`

**Authorization Properties:** You must supply at least one way of authorizing the request. These properties may also be supplied to the `<RevOpsAuth />` component and passed down via prop drilling. 

| Prop        |       type       | Description                                                                    |
| ----------- | :--------------: | :----------------------------------------------------------------------------- |
| publicKey   | PropTypes.string | RevOps API Public Key.                                                         |
| accessToken | PropTypes.string | RevOps API JWT.                                                                |
| getToken()  |  PropTypes.func  | A callback method to retrieve a token. **Required** when editing an Instrument |

| Prop                 | type                                                                | Description                                                                                                                                                                                                    |
| -------------------- | :------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| account              | PropTypes.object                                                    | Initial account object, must include at least `accountId`.                                                                                                                                                                                     |
| logo                 | PropTypes.string                                                    | URL to your company logo                                                                                                                                                                                       |
| method               | PropTypes.oneOf(['ach', 'credit-card', 'plaid'])                    | Sets the current method of the `<PaymentMethod />`                                                                                                                                                             |
| methods              | PropTypes.arrayOf(PropTypes.oneOf(['ach', 'credit-card', 'plaid'])) | List of supported payment methods.                                                                                                                                                                             |
| saveRef              | PropTypes.shape({ current: PropTypes.any })                         | Assign a ref to add an external save button. If assigned, it will hide built-in buttons.                                                                                                                       |
| inputStyles          | PropTypes.object                                                    | Inline CSS Style definition to customize the form.                                                                                                                                                             |
| overrideProps        | PropTypes.object                                                    | See [Using Override Props](https://github.com/revops-io/revops.js/wiki/Using-Override-Props) for more details                                                                                                  |
| loadingState         | PropTypes.node                                                      | Any element that can be rendered by React that appears while the form is loading. When set to false the form will appear while loading.                                                                        |
| apiOptions           | PropTypes.object                                                    | Optional configuration properties that you can use to override a specific environment, or select a different api environment. Example: `apiOptions={{ env: 'sandbox' }}`. See [Advanced-Usage-Options](https://github.com/revops-io/revops.js/wiki/Advanced-Usage-Options) for more info. |
| showInlineError      | PropTypes.bool                                                      | When set to `false` inline errors will not appear.                                                                                                                                                             |
| showNetworkError     | PropTypes.bool                                                      | When set to `false` the default network error warnings will not appear. |
| showCardLink         | PropTypes.bool                                                      | When set to `false` it will disable the `Pay by credit card instead` link.                                                                                                                                     |
| showACHLink          | PropTypes.bool                                                      | When set to `false` it will disabl the `Pay by credit card instead` link.                                                                                                                                      |
| achLink | PropTypes.node | Customized link that switches to the ACH payment method. [See Using Custom Labels for more info.](https://github.com/revops-io/revops.js/wiki/Styling-Revops-js-Components/_edit#using-custom-labels) |
| creditCardLink | PropTypes.node | Customized link that switches to the credit card payment method. [See Using Custom Labels for more info.](https://github.com/revops-io/revops.js/wiki/Styling-Revops-js-Components/_edit#using-custom-labels) |
| plaidLink | PropTypes.node |  Customized link that switches to the Plaid payment method. [See Using Custom Labels for more info.](https://github.com/revops-io/revops.js/wiki/Styling-Revops-js-Components/_edit#using-custom-labels) |
| creditCardLabel | PropTypes.node | User-defined header used for the ACH payment method. |
| achLabel | PropTypes.node | User-defined header used for the credit card payment method. |
| plaidLabel | PropTypes.node | User-defined header used for the Plaid payment method. |
| defaultMethod (dep.) | PropTypes.oneOf(['ach', 'credit-card', 'plaid'])                    | Replaced by the `method` property                                                                                                                                                                              |


**Note:** In the `method` and `defaultMethod` property **"card"** has been rename to **"credit-card"**.

## Using Payment Method to Target a RevOps API

| account.email | account.accountId | account.id | instrument.id | Resulting API actions                                                |
| :-----------: | :---------------: | :--------: | :-----------: | :------------------------------------------------------------------- |
|               |                   |            |               | **No-op**, not enough information to create an account               |
|      ✅       |        ✅         |            |               | Creates an account and adds an Instrument using the **Accounts API**    |
|      ✅       |        ✅         |     ✅     |               | Adds an Instrument to the Account using the **Instrument API**       |
|      ✅       |        ✅         |     ✅     |      ✅       | Updates the selected payment Instrument using the **Instrument API** |

## Working with Instruments

Similar to the `Account` object you may also provide an `Instrument` to the component to seed initial values. This can be helpful if you already have the `holder_name` property. See more in the official docs, [Instrument API](https://www.revops.io/docs/rest-api/instruments)

```jsx
<PaymentMethod
  publicKey={publicKey}
  instrument={{
    isPrimary: true,
    holderName: "Florence Izote"
  }}
  account={{
    accountId: "your-account-id",
    email: "fizote@example.com"
  }}
  methods={["credit-card", "ach"]}
/>
```

**Tip:** When testing, we often input the test values for the `holderName`, `cardNumber`, `accountNumber` and `routingNumber`, to avoid having to fill them in every time.
