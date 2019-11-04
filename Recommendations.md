### What is the best way to authorize revops.js?
We recommend that you implement the __getToken()__ method for authorization since it is required when making certain requests. It is also managed by the revops-js component, which helps tap into new features without having to change your current auth workflow. 

### Should I use the `<PaymentMethod />` or `<SignUp />` component?
The `<PaymentMethod />` component is best when using __self-service__ or __pay-as-you-go__ pricing since it allows you to activate new customers quickly.

The `<SignUp />` component is best when you want to collect information on potential customers and want to have sales reach out to complete the onboarding process. Typically best when you are getting a customer started on a __free trial__ and want __sales__ to reach out later. 