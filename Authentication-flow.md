# Authorization Code Flow with Proof Key for Code Exchange (PKCE)

In the Buzz! system, we choose Auth0 as a 3rd-party system to help us handle security concerns.
* The reason for choosing Auth0: It's the only system that we've known. We'll compare it to other systems later.

For native mobile applications or single-page applications, Auth0 uses Authorization Code Flow with PKCE which has the flow described as the following picture: 

![https://auth0.com/docs/flows/concepts/auth-code-pkce](https://cdn2.auth0.com/docs/media/articles/flows/concepts/auth-sequence-auth-code-pkce.png)

For more details please refer to https://auth0.com/docs/flows/concepts/auth-code-pkce.

# Mobile Application Implementation
## Approaches for the login flow

There are two approaches suggested by Auth0 to handle the login flow:
1. Auth0 Universal login or Browser-based login flow
1. Native login flow on mobile devices

According to the document at https://auth0.com/docs/design/browser-based-vs-native-experience-on-mobile, Browser-based login flow or Universal login is recommended by Auth0 because it has some advantages such as:
* Browser-based login flow supports implementing Single Sign-on (SSO) in the technique that is compliant with the OAuth 2.0 specifications
  * We can implement SSO with the native flow by storing Refresh Tokens on a shared keychain, but it is not compliant with the OAuth 2.0 specifications
* Take advantage of Google SmartLock to synchronize sessions across devices
* Using a browser-based flow protects us from phishing and security issues.
  * With a native login flow, an unauthorized party could decompile or intercept traffic to/from your application to get the Client ID and authentication URL.
* Etc.

However, we will choose the Native login flow to get an opportunity of practicing mobile UI implementation 😂.

## Configurations
Go through this page https://auth0.com/docs/getting-started/the-basics for:
* Learning the basic terms
* Setting up an account, tenants, and domains

Go through this page https://auth0.com/docs/architecture-scenarios/mobile-api/part-2 for:
* Setting up an application and an API
* Installing the authorization extension
* Configuring permissions and roles
