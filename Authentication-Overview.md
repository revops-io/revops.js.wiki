# Authentication

When users enter their payment information into your revops.js application they are submitting sensitive financial data that must be kept secure and confidential.  To keep this data secure, the RevOps platform requires that all revops.js requests be authenticated with an API key or access token.  The method that you use to will depend on the use-case or task you want to accomplish.

The two methods that are currently supported through revops.js:

| Method | Security Level | Use Cases|
| -- | -- | -- |
| API Key | Long lived public API key | Publicly accessible user account creation pages |
| Access tokens | Limited scopes and lifetimes | Updating payment instruments, Viewing instrument data |

The API key method is suitable for publicly accessible account creation pages.  This key has a limited scope and cannot be used to access data or perform operations beyond those required to create new accounts.

The Access token lets you request additional scopes to access additional information and . To keep your information secure, these access tokens are limited both in scope and expire. 