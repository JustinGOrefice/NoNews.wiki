# Publishing to the App Store and Google Play

Publishing uses EAS (`npx eas-cli@latest build`), which builds in the cloud, so no Mac is needed
for the iOS build.

You'll need:

- An Apple Developer account ($99/yr).
- A Google Play developer account ($25 once).

Before the first build, set `ios.bundleIdentifier` and `android.package` in `app/app.json`.
Check the [[Donate Button]] rules before enabling donations in a store build.
