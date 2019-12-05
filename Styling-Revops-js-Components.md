Revops-js provides a number of ways to style its components. This can be essential to preserving your branding when integrating. 

__Note:__ Revops-js uses secure iframes for the data collection and tokenization which can make them difficult to style using normal CSS. Fortunately, revops-js provides the `inputStyles` property to pass styles directly to the iframe.

| Prop     |      type      |  Description |
|----------|:--------------:|:-------------|
| inputStyles | PropTypes.object | Styles for input fields. `&:focus` state can also be styled. |
| buttonStylesPrimary | PropTypes.object | Styles for your primary CTA. |
| sectionStyle | PropTypes.object | Styles provides to the outer most component.  |
| cardWidth (dep.) | PropTypes.object | Replaced by `sectionStyle`  |
| achLink | PropTypes.node | Customized link that switches to the ACH payment method. [See Using Custom Labels for more info.](https://github.com/revops-io/revops.js/wiki/Styling-Revops-js-Components/_edit#using-custom-labels) |
| creditCardLink | PropTypes.node | Customized link that switches to the credit card payment method. [See Using Custom Labels for more info.](https://github.com/revops-io/revops.js/wiki/Styling-Revops-js-Components/_edit#using-custom-labels) |
| plaidLink | PropTypes.node |  Customized link that switches to the Plaid payment method. [See Using Custom Labels for more info.](https://github.com/revops-io/revops.js/wiki/Styling-Revops-js-Components/_edit#using-custom-labels) |
| creditCardLabel | PropTypes.node | User-defined header used for the ACH payment method. |
| achLabel | PropTypes.node | User-defined header used for the credit card payment method. |
| plaidLabel | PropTypes.node | User-defined header used for the Plaid payment method. |

You can use CSS properties to customize the appearance of `<PaymentMethod />` and `<SignUp />. Most common are:
- `background`
- `border`
- `borderRadius`
- `color`
- `fontSize`
- `lineHeight`
- `padding`

__Example of Custom Styling__
```jsx
<PaymentMethod
  publicKey={publicKey}
  account={{
    accountId: accountId,
    email: email
  }}
  achLabel={false}
  plaidLabel={<h1>Plaid Label</h1>}
  inputStyles={{
    background: '#eeeeee',
    borderRadius: '2px',
    padding: '4px 8px',
    fontSize: '18px',
    lineHeight: '20px',
    outline: 'none',
    transition: 'all .15s ease-in-out 0s',
    border: '2px solid mistyrose',
    boxSizing: "border-box",
    '&:focus': { // the focus pseudo-class
      background: '#ffffff',
      border: `2px solid papayawhip`
    },
    '&::placeholder': {
      color: '#ccc',
    },
  }}
/>
```

## Using Custom Labels
When using the custom `creditCardLabel` `achLabel` & `plaidLabel` properties you __MUST__ control the current `method` __explicitly__. The internal state management will be __disabled__ anytime the `method` property is defined on the `<PaymentMethod />`. See the example below for a managed solution for controlling the current `method`.

__Example:__

```jsx
<PaymentMethod
  method={this.state.method} // required when using custom labels
  achLink={<p onClick={() => this.setState({ method: "ach" })}>Pay by Bank</p>}
  creditCardLink={
    <p onClick={() => this.setState({ method: "credit-card" })}>Pay by CC</p>
  }
  plaidLink={
    <p onClick={() => this.setState({ method: "plaid" })}>Pay by Plaid</p>
  }
/>
```



