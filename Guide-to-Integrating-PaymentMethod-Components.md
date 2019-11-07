The [PaymentMethod](https://github.com/revops-io/revops.js/wiki/Payment-Method) component works with minimal modification but often users are looking for a deeper integration. This guide dives into some of the ways you can integrate the <PaymentMethod /> component into a larger workflow.

## Pre-flight Checklist
For this guide you will need:
- A RevOps Account, see https://www.revops.io
- The public key from `https://<your_instance>.revops.io/integrations/api/key`
- A React app, see [Create React App](https://github.com/facebook/create-react-app)
- About 10 minutes

### You may also find these articles helpful
- [Payment Method Component](https://github.com/revops-io/revops.js/wiki/Payment-Method)
- [Using Callbacks](https://github.com/revops-io/revops.js/wiki/Using-Callback-to-Integrate-Revops-js)
- [Using Refs](https://github.com/revops-io/revops.js/wiki/Using-Refs-with-Revops-js)

## Step 0
Start by installing revops-js from the terminal.

```bash
npm install --save revops-js
# or
yarn add revops-js
```

## Step 1
Let's start with an app that only collects an email address. 

```jsx
import React, { Component } from 'react'

export default class App extends Component {
  constructor(props) {
    super(props)
    this.state = {
      email: '',
      success: false,
    }
  }

  submitSecure = () => {
    // more on this soon
  }

  render() {
    return (
      <div className="revops-demo">
        <div>
          <label>
            Email
            <input type="text" name="email"
              onChange={e => this.setState({ email: e.target.value })}
            />
          </label>
          <input type="submit" onClick={this.submitSecure} />
          {this.state.success === true &&
            <h1>Details Saved!</h1>
          }
        </div>
      </div>
    )
  }
}
```


## Step 2
Next, let's add some callbacks and a ref to coordinate the submission process. In this example, we implement the `onError`, `onValidationError` and the `onComplete` callback. 

```jsx 
// this callback is called when an error occurs in revops-js
onError = ({ message, http_status }) => {
  this.setState({ error: true, errorMsg: message })
}

onValidationError = (errors) => {
  console.warn(errors)
  this.setState({ formDirty: true })
}

onComplete = (accountObject) => {
  this.setState({ success: true, accountObject })
}
```

See [Using Callbacks](https://github.com/revops-io/revops.js/wiki/Using-Callback-to-Integrate-Revops-js) for more details.

## Step 3
Next, we create a React.ref in the constructor and finish defining our `submitSecure` method.

``` jsx 
constructor(props) {
  super(props)
  this.state = {
    email: '',
    success: false,
  }

  // we create a ref so we can call the onSubmit method of the <PaymentMethod />
  this.saveRef = React.createRef()
}

submitSecure = () => {
  // tell the revops form to submit itself
  if (!!this.saveRef === true) {
    this.saveRef.current.onSubmit()
  }
}
```

See [Using Refs](https://github.com/revops-io/revops.js/wiki/Using-Refs-with-Revops-js) for additional information. 

## Step 4
Next, let's import the <PaymentMethod /> component. Then we need to supply the `accountId`, `publicKey` and `email` property in order to access the API. We also want to supply the `saveRef` and the callbacks we defined in Step 2 & 3. 

Our render method should look like this. Notice how we are using the email state to supplement the account model. 

```jsx
 render() {
    const {
      publicKey = "pk_sandbox_<your-api-key>",
      accountId = "your-acct-id",
    } = this.props;

    return (
      <div className="revops-demo">
        <div>
          <label>
            Email
            <input type="text" name="email"
              onChange={e => this.setState({ email: e.target.value })}
            />
          </label>
          <PaymentMethod
            account={{
              accountId,
              email: this.state.email,
            }}
            publicKey={publicKey}
            methods={['credit-card', 'ach']}

            // callback to provide information to the parent component
            onComplete={this.onComplete}
            onValidationError={this.onValidationError}
            onError={this.onError}

            // the saveRef allows us to control the component and disables the built in buttons
            saveRef={this.saveRef}
          />
          <input type="submit" onClick={this.submitSecure} />
          {this.state.success === true &&
            <h1>Details Saved!</h1>
          }
        </div>
      </div>
    )
  }
```

## Wrapping Up
Let's recap. We added revops-js using `npm` or `yarn`. From there we imported the <PaymentMethod /> component and added the additional form elements we needed. Next, we added the necessary properties and callbacks to control the element and then added a reference to the object using the `saveRef` property. 


### Next
- [Styling Revops-js Components](https://github.com/revops-io/revops.js/wiki/Styling-Revops-js-Components)
- [Authentication Overview](https://github.com/revops-io/revops.js/wiki/Authentication)
- [Advanced Usage Options](https://github.com/revops-io/revops.js/wiki/Advanced-Usage-Options)



