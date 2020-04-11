# Authorization Code Flow with Proof Key for Code Exchange (PKCE)

In the Buzz! system, we choose Auth0 as a 3rd-party system to help us handle security concerns.
* The reason for choosing Auth0: It's the only system that we've known. We'll compare it to other systems later.

For native mobile applications or single-page applications, Auth0 uses Authorization Code Flow with PKCE which has the flow described as the following picture: 

![https://auth0.com/docs/flows/concepts/auth-code-pkce](https://cdn2.auth0.com/docs/media/articles/flows/concepts/auth-sequence-auth-code-pkce.png)

For more details please refer to https://auth0.com/docs/flows/concepts/auth-code-pkce.
