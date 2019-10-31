The revops-js `<PaymentMethod />` component allows you to build custom integrations for updating existing payment instruments. 

Due to the tokenization process, you will not be able to view the existing values. Revops-js will load the correct form depending on the method and preserve untokenized values like `currency`, but displaying the tokenized values would likely lead to confusion. 

__Required Properties__

| Property      | Definition    |
| ------------- |:--------------|
| account.id    | The id assigned to the account by RevOps |
| account.accountId | The id assigned to the account by you |
| instrument.id | The id assigned to the instrument you wish to edit  |
| getToken() | A callback that uses the above instrument to get the JWT needed to retrieve the instrument |

__Note:__ Currently, this workflow is only supported with the getToken() callback method. See [Build a Secure Auth Token Server](https://github.com/revops-io/revops.js/wiki/Build-a-Secure-Auth-Token-Server) for more information.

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




__Optionally__ you may provide the `getToken()` callback and the account information to the `<RevOpsAuth />` component.


