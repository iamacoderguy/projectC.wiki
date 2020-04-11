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
* Setting up an application
* Installing the authorization extension
* Configuring permissions and roles

## Implementation
Go through this page https://auth0.com/docs/quickstart/native/react-native for:
* Installing dependencies
* Configuring for Android and iOS
* Getting started to the Universal login flow

Go through this source code https://github.com/auth0-samples/auth0-react-native-sample/tree/Embedded/01-Custom-Form, at `./app/components/Login.js` to see an example of the Native login flow.

For more details of the `react-native-auth0` APIs, please refer to https://github.com/auth0/react-native-auth0

Basically, in the Native login flow:
* The app will create the login form by itself instead of using Auth0 form at step 4
* The app will call authenticate API with parameters such as credentials, scope, etc.
* The SDK will help us handle the Code Verifier and the Code Challenge at step 2
* The SDK will help us exchange the user's credentials, code verifier and code challenge with the access token
* The Access Token contains basic information of the user such as id, permission, etc.
* To get more information about the user, we can use getUser http://auth0.github.io/react-native-auth0/Users.html#.getUser

# Backend Implementation
## Configurations
Go through this page https://auth0.com/docs/architecture-scenarios/mobile-api/part-2 for:
* Setting up an API
* Installing the authorization extension (if not yet)
* Configuring permissions and roles

## Implementation
Go through this page https://auth0.com/docs/quickstart/backend/nodejs#validate-access-tokens for:
* Installing dependencies
* Setting up a middleware to validate the access token sent by the application at step 10
* Integrating the middleware to do authorization for our APIs