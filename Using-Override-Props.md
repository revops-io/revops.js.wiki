`overrideProps` are a means to customize individual form elements. They are explicit definitions that allow you to override certain properties like the placeholder text. 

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

## Allowed Properties

| Property    | Type      | Definintion                                                |
| :---------- | :-------- | :--------------------------------------------------------- |
| placeholder | Proptype.string   | Modifies the placeholder text of the form element          |
| color       | Proptype.string   | Modifies the color of the valid text in the form element   |
| errorColor  | Proptype.string   | Modifies the color of the invalid text in the form element |
| css         | Proptype.object() | CSS in JS declaration for the form element                 |

### Special Properties

The properties are only applied to certain form fields.

| Property     | Type                                 | Definintion                                  |
| :----------- | :----------------------------------- | :------------------------------------------- |
| showCardIcon | Proptype.oneOf([object, bool])       | Determines whether the card icon will appear. See below |

Let's look at what it would like if we want the card icon to appear on the left and not the right side.

## Usage

Each key corresponds to the id of the DOM element.

```html
<div id="card-number" class="field card-name-container"></div>
```

### Possible Keys

__Credit Card__
* card-cvc
* card-name
* card-number
* card-expdate
* card-postalcode

__ACH__
* bank-name
* bank-postalcode
* bank-holder-name
* bank-account-country
* bank-account-type
* bank-account-number
* bank-routing-number

__SignUp Component__
* signup-email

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
