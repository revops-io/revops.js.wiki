To edit an instrument, provide an instrument `id` to the <PaymentMethod /> component along with the account information needed to authenticate the account, `accountId`, account `id`, and a callback to get the token. 
```jsx
<PaymentMethod
  getToken={this.getToken} // auth callback to get JWT
  account={{
    accountId: "your-account-id", // external id to get token
    id: 'acct_<revops_account_id>' // revops account id to generate the URI
  }}
  instrument={{
    id: 'inst_<instrument_to_edit>', // instrument to edit 
  }}
/>
```
