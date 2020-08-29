The app uses the following [RemoteConfig](https://firebase.google.com/docs/remote-config) settings:

- `filter_diaspora_forms` - choose whether to hide diaspora forms for observers that are not in diaspora. The monitoring can take part in polling stations located in the country or in diaspora (the counties are marked with a `diaspora` flag in db). Sometimes there are forms that need filling in just for observers in diaspora. The flag is used in order to decide if we need to filter out some forms in the apps.

The following will be implemented in https://github.com/code4romania/mon-vot-android-kotlin/issues/189
- `android_check_update_available`
- `android_force_update`

