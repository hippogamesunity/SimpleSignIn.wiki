## DISCLAIMER
I'm not a developer of **Unity Authentication Service** and can't provide support about it. Please consider this article as some experience share.
Before you start, please refer to [Unity Player Accounts](https://docs.unity.com/ugs/en-us/manual/authentication/manual/unity-player-accounts).

## Google
As [Tutorials/Google](https://docs.unity.com/ugs/en-us/manual/authentication/manual/platform-signin-google) article says, we can use `AuthenticationService.Instance.SignInWithGoogleAsync` which accepts Id Token (JWT). Id Token is an encoded string that contains all requested information about the user and is signed with a digital signature.
1. Open Package Manager and import `Authentication` package (import Samples as well).
2. Open GoogleAuthSettings SO (inside Resources) and copy `Client Id Desktop` (for testing in Editor) or `Client Id Generic` (for testing on Android/iOS/UWP).
3. Go to `Project Settings > Services > Authentication`, add Google Identity Provider and set `Client ID`. Please refer to Limitations below.
4. Refer to `Example.cs` and find `UnityAuthenticationWithIdToken()`
	- Get ID Token with `GoogleAuth.GetIdTokenAsync()`
	- Initialize AuthenticationService
	- Call SignInWithGooglePlayGamesAsync with your ID Token

### Limitations
We use different credentials for different platforms, and they have different Client ID. Unfortunately, Google Identity Provider accepts the only Client ID, so we can't make it work for all platforms. In fact, Unity Authentication Service just validates "aud" property of ID Token (JWT), and it's expected to be the same as that was used to obtaint the ID Token. If you're making a game for Android/iOS/UWP, this is not an issue for you.

### Notes
`SignInWithGooglePlayGamesAsync` does not work. Anyway, you can obtain Authorization Code with `GoogleAuth.GetAuthorizationCodeAsync()`, please refer to `UnityAuthenticationWithAuthCode()` inside `Example.cs`.

## Other platforms
Integration with other platforms has not been tested yet. Please share your experience in our Discord channel.