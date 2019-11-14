Revops-js provides a number of ways to style its components. This can be essential to preserving your branding when integrating. 

__Note:__ Revops-js uses secure iframes for the data collection and tokenization which can make them difficult to style using normal CSS. Fortunately, revops-js provides the `inputStyles` property to pass styles directly to the iframe.

| Prop     |      type      |  Description |
|----------|:--------------:|-------------:|
| inputStyles | PropTypes.object | Styles for input fields. `&:focus` state can also be styled. |
| buttonStylesPrimary | PropTypes.object | Styles for your primary CTA. |
| sectionStyle | PropTypes.object | Styles provides to the outter most component.  |
| cardWidth (dep.) | PropTypes.object | Replaced by `sectionStyle`  |

You can use CSS properties to customize the appearance of `<PaymentMethod />` and `<SignUp />. Most common are:
- `background`
- `border`
- `borderRadius`
- `color`
- `fontSize`
- `lineHeight`
- `padding`

__Example of Custom Styling__
```
<PaymentMethod
  publicKey={publicKey}
  account={{
    accountId: accountId,
    email: email
  }}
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

