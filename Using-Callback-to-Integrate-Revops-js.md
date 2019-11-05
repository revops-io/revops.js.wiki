Revops-js provides callbacks that can be used to implement custom validation or error handling. They are particularly useful when you need to keep branding consistent or need to integrate revops-js with an existing application.

### `onComplete`
This callback is triggered when the revops-js component successfully submits its information and returns the [Account Object](#Account-Object-`<PaymentMethod-account={{-...-}}-/>`) that has been created.

This is the ideal time to capture and extend the data model for your specific needs.

### `onValidationError`
This callback returns the form's state when a validation error is detected. Validation errors are handled locally and are not submitted to the server. This is useful in larger workflows where the next step is dependent on the success of the previous one.

#### Validation Error Properties

| Property | Description |
|----------|:------------|
| isDirty | Checks if you put any changes to the field
| isFocused | Shows if the field in focus right now
| errorMessages | An array of error messages for a specific field
| isValid | Shows field validity
| name | Shows field name
| isEmpty | Determines whether the field is empty
| elementId | DOM element with validation error

__Example Validation Error__
``` jsx
{
  "billing_preferences.cardNumber": {
    "isDirty": false,
    "isFocused": false,
    "errorMessages": [
      "is required"
    ],
    "isValid": false,
    "name": "billing_preferences.cardNumber",
    "elementId": "card-number"
  },
  /*...*/
}
```

### `onError`
The `onError` callback is called when the form submission process is unsuccessful. This typically indicates a configuration issue or a problem with a network request as validation is handled locally and will not reach the server.

__Example Error__
```jsx
{
  "http_status": 401,
  "message": "Unauthorized",
  "code": "invalid_auth"
}
```

| Code | Meaning |
|--------|:--------|
| invalid_auth | This indicates a problem with authentication. |
| invalid_param | One or more of the required parameters are missing. |
| invalid_param_dup | This happens when a duplicate email address is detected. |
| plaid_timeout | The Plaid authentication has timed out. |
| unknown | This is is for all unhandled errors on the backend.  |

__Additional HTTP Statuses__

| Status | Meaning |
|--------|:--------|
| 200s | OK Everything worked as expected.
| 400  | RevOps API bad request.
| 401  | RevOps API access denied. Update your `publicKey`.
| 404  | The requested resource doesn't exist.
| 500s | Server errors, contact [RevOps](https://revops.io) for assistance.


### Callback Example

```jsx
import React, { Component } from 'react'

import {
  PaymentMethod,
} from 'revops-js'

import "revops-js/themes/defaultStyles.css"

class App extends Component {

  // this callback is called when an error occurs in revops-js
  onError = ({error}) => {
    let errorMessage =  'Please contact support'
    if (error.http_status < 500) {
      errorMessage = error.message
    }
    this.setState({error: true, errorMessage})
  }

  // If you'd like to save the data on your own platform in a PII-safe way, use the response object.
  onComplete = (accountObject) => {
    console.log(accountObject)
  }

  render() {
    const { email } = this.props
    return (
      <div className="ui container">
        <PaymentMethod
          publicKey="pk_sandbox"
          methods={['card', 'ach', 'plaid']}
          account={{
            accountId: "100000-3",
            email,
          }}
          onComplete={this.onComplete}
          onError={this.onError}
          onValidationError={(validationErrors) => {
            this.setState({ validationErrors })
          }}
        />
        {this.state.success === true &&
          <p className="confirmation-msg"> Details Saved! </p>
        }
        {this.state.formDirty === true &&
          <p className="validation-msg"> Form Not Complete </p>
        }
        {this.state.error === true &&
          <p className="error-msg"> {this.state.errorMsg} </p>
        }
      </div>
    )
  }
}
```