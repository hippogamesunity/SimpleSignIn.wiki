# Common
### General steps before you start troubleshooting
1) Create a new empty project;
2) Import the latest asset version from the Asset Store;
3) Refer to the manual and make platform specific changes (for Android, copy AndroidManifestExample.xml to Plugins/Android/AndroidManifest.xml);
4) Build, run and test on a device;
5) If it works, find a difference in setup with your main project;
6) If it doesn't work, contact me on Discord;

### The app is not resumed/launched after I perform sign in on Android
* Check custom URI scheme in AndroidManifest.xml;
* Some web browsers may block deep links by default (like Samsung Browser). We guaranty support for Google Chrome, Safari and Firefox;

# Google
### Google shows errors in the sign in window
* Check OAuth client ID that you've created in Google Cloud;

### Google sign-in doesn't work from emulators
* For security reasons Google allows OAuth in trusted browsers only. Requests from embedded browsers (web views) and emulators may be blocked;