```jsx
<PaymentMethod
  overrideProps={{
    "card-number": {
      errorColor: "#B33A3A"
    },
    "card-name": {
      placeholder: "Your Placeholder"
    }
  }}
/>
```

## Allowed properties

| Property        | Type       | Definition                                                                                 |
| :-------------- | :--------- | :------------------------------------------------------------------------------------------ |
| label           | string     | Modifies the label text above the input. This text will also be used in the error message for that field. |
| placeholder     | string     | Modifies the placeholder text of the form element.                                          |
| color           | color      | Modifies the color of the valid text in the form element.                                   |
| errorColor      | color      | Modifies the color of the invalid text in the form element.                                 |
| css             | CSS in JS  | CSS declaration for the form element.                                                       |
| errorMsg        | React node | Anything that can be rendered that should take the place of the default validation message. |
| showInlineError | boolean    | Overrides the current `showInlineError` setting for the particular form element.            |
| autoFocus       | boolean    | When `true` it focused the form element when loaded.                   |
| hide            | boolean    | When `true` the form element will be hidden. Only available for`bank-postalcode` and `card-postalcode` |                  

### Special Props

The properties are only applied to certain form fields.

| Property     | Type                                 | Definintion                                  |
| :----------- | :----------------------------------- | :------------------------------------------- |
| showCardIcon | bool or CSS in JS                    | Determines whether the card icon will appear |
| options      | shape({value: string, text: string}) | Options for selects                          |

Let's look at what it would like if we want the card icon to appear on the left and not the right side.

###

Each key corresponds to the id of the DOM element.

```html
<div id="card-number" class="field card-name-container"></div>
```

#### Possible Keys

**Credit Card**

- card-cvc
- card-name
- card-number
- card-expdate
- card-postalcode

**ACH**

- bank-name
- bank-postalcode
- bank-holder-name
- bank-account-country
- bank-account-type
- bank-account-number
- bank-routing-number

**SignUp Component**

- signup-email

Here is how we can move the card icon the left of the input field

```jsx
<PaymentMethod
  overrideProps={{
    "card-number": {
      showCardIcon: {
        left: "5px"
      },
      css: {
        boxSizing: "border-box",
        paddingLeft: "45px",
        paddingRight: "0"
      }
    }
  }}
/>
```
