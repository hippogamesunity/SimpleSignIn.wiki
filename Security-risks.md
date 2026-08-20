### Storing client secrets
In some scenarios, `AuthSettings` may contain `Client Secret` (or `Private Key`) that can be used for token exhange, refreshing and revoking access tokens. Some platforms require `Client Secret` to refresh and revoke access tokens, and other don't.

> Discovering an OAuth client secret is insecure because it allows attackers to impersonate your legitimate application, steal user data, and perform actions on their behalf, especially in "public clients" (SPAs, mobile/desktop apps) where secrets are easily extracted from code, leading to unauthorized token access and phishing via stolen codes and controlled redirect URLs, effectively bypassing security layers.

However, some platforms require `Client Secret` (or `Private Key`) in specific cases, even if PKCE (Proof Key for Code Exchange) is used.

Simple Sign-In assets always implement PKCE when possible.

> PKCE does not hide or protect the embedded client_secret from being extracted via reverse engineering. Instead, it ensures that even if the client_secret is leaked, an attacker cannot misuse it to intercept and exploit authorization codes from other users.

Recommendations:
1. Set minimal access scopes for your OAuth client (usually you need only `user_info` or similar).
2. Delegate client secrets to `Authorization Middleware` and do not store them inside your app (under development).

### Google
When using the Desktop or Web Application credential type, Google OAuth 2.0 strictly requires providing a client_secret during the token exchange flow. From a security standpoint, desktop apps (as well as WebGL apps made with Unity) are inherently Public Clients, meaning any embedded secret can be easily extracted via reverse engineering or traffic inspection.Google's implementation treats the desktop client_secret as a static identifier (essentially a secondary client ID) rather than a true confidential password. To mitigate the risks of this compromise, the flow relies heavily on the loopback IP/custom URI redirect_uri restrictions. To ensure robust security, developers must always combine this flow with PKCE (Proof Key for Code Exchange). PKCE dynamically protects the authorization code exchange process, rendering the leaked static client_secret useless for session interception.

[Google OAuth 2.0 Authorization Code (with PKCE) requires a client secret [duplicate]](https://stackoverflow.com/questions/76528208/google-oauth-2-0-authorization-code-with-pkce-requires-a-client-secret)

### Hiding private keys
You can delegate operations that require private keys to `Authorization Middleware`. Just press `Hide Client Secrets` from `AuthSettings`. Your private key will be stored on our backend, while your app receives a key ID and does not store private keys anymore. When required, you delegate `OAuth Middleware` operations like `CodeExchange` or `RefreshAccessToken` by passing the key ID.

Implemented in: Simple Sign-In with Google.