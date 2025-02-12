# DISCLAIMER
I'm not a developer of **Firebase** and can't provide support for it. Please refer to Firebase docs and consider this article as some experience sharing.

# Apple
As Firebase requires that `nonce` should be hashed with SHA256 for further JWT validation, you can generate a random `nonce` and pass it to `SignIn` method as an optional parameter. It will be hashed, URL-endoded and passed to Apple with your authorization request.

More info: https://firebase.google.com/docs/auth/ios/apple

# Google and other platforms
Please share your experience in our Discord channel.