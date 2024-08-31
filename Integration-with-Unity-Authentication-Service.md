# DISCLAIMER
I'm not a developer of **Unity Authentication Service** and can't provide support about it. Please consider this article as some experience share.
Before you start, please refer to [Unity Player Accounts](https://docs.unity.com/ugs/en-us/manual/authentication/manual/unity-player-accounts).

# Google
As [Tutorials > Google](https://docs.unity.com/ugs/en-us/manual/authentication/manual/platform-signin-google) article says, we can use `AuthenticationService.Instance.SignInWithGoogleAsync` which accepts Id Token (JWT). Id Token is an encoded string that contains all requested information about the user and is signed with a digital signature.
1. Open Package Manager and import `Authentication` package (import Samples as well)
2. Open GoogleAuthSettings SO (inside Resources) and copy `Client Id Desktop` (for testing in Editor) or `Client Id Generic` (for testing on Android/iOS/UWP)
3. Go to `Project Settings > Services > Authentication`, add Google Identity Provider and set `Client ID` (refer to Limitations below)
4. Refer to `Example.cs > UnityAuthenticationWithIdToken()`

### Code example
```csharp
var idToken = await GoogleAuth.GetIdTokenAsync();

await Unity.Services.Core.UnityServices.InitializeAsync();

var authService = Unity.Services.Authentication.AuthenticationService.Instance;

await authService.SignInWithGoogleAsync(idToken);
```

### Limitations
We use different credentials for different platforms, and they have different Client ID. Unfortunately, Google Identity Provider accepts the only Client ID, so we can't make it work for all platforms. In fact, Unity Authentication Service just validates "aud" property of ID Token (JWT), and it's expected to be the same as that was used to obtaint the ID Token. If you're making a game for Android/iOS/UWP, this is not an issue for you.

### Notes
`SignInWithGooglePlayGamesAsync` does not work. Anyway, you can obtain Authorization Code with `GoogleAuth.GetAuthorizationCodeAsync()`, please refer to `UnityAuthenticationWithAuthCode()` inside `Example.cs`.

### Google Id Token example
`eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyZjgwYzYzNDYwMGVkMTMwNzIxMDFhOGI0MjIwNDQzNDMzZGIyODIiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJodHRwczovL2FjY291bnRzLmdvb2dsZS5jb20iLCJhenAiOiIyNzU3MzEyMzM0MzgtdjFhbmw2MTYxMW1tZXI2b2hxZXM5YTMxMG1rYzJkaTguYXBwcy5nb29nbGV1c2VyY29udGVudC5jb20iLCJhdWQiOiIyNzU3MzEyMzM0MzgtdjFhbmw2MTYxMW1tZXI2b2hxZXM5YTMxMG1rYzJkaTguYXBwcy5nb29nbGV1c2VyY29udGVudC5jb20iLCJzdWIiOiIxMTYwOTM5MzIzNjQzODc0MTExOTIiLCJlbWFpbCI6ImhpcHBvZ2FtZXN1bml0eUBnbWFpbC5jb20iLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiYXRfaGFzaCI6IkFoRzFpcE1SZmtCZFBrWU5qTk1hTXciLCJuYW1lIjoiSGlwcG8gR2FtZXMiLCJwaWN0dXJlIjoiaHR0cHM6Ly9saDMuZ29vZ2xldXNlcmNvbnRlbnQuY29tL2EvQUNnOG9jSmphYUY0UlVHVy1TMTJzclRpX19qTjdDbkFRUXZwVHRLcU1wMTlSX3JhUWFyN3hMdlI9czk2LWMiLCJnaXZlbl9uYW1lIjoiSGlwcG8iLCJmYW1pbHlfbmFtZSI6IkdhbWVzIiwiaWF0IjoxNzI1MTExMDU2LCJleHAiOjE3MjUxMTQ2NTZ9.upVFl_deSbvT5PZwpTJGreb75xCI3HtJYW71x9xDBTpQ2iHliDVhtRhuNjuwfA0KsURc7gLy1stHZbLuTg8SV4g2Ve3eg_12lIiaZVkNylFpF_RwTBd9Pljhmx5pFaN6NVPzx4AiHrBDXPL9Sde0i0dBdYF7f-hytYB5ZP9qb2TqVDidqjfpDe20UWlwI6SDg0ngMMOL60-hvTOhsh0dotquj-sSIhd4018PYco2Ba4IpGNl12rUqN3GydNXGvSW5Q_ojh6y58n-ihgd_fXe1ha7iFg6nVCbKEpkGGV-MelzKzyo9Dmh7BgTSs4WwDYoj0dKc-dbVwDyFZckqwEgGw`

### More
Visit [JWT.io](https://jwt.io/) to decode Id Tokens (JWT).

# Other platforms
Integration with other platforms has not been tested yet. Please share your experience in our Discord channel.