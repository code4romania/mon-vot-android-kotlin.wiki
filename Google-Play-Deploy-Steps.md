**Put Firebase analytics and crashlytics in place**
* add google-services.json file in the app folder
* make sure apply plugin lines are not commented out in build.gradle

**Setup for Fastlane**
* add `fastlane/gpa.json` in order to use fastlane for deploying - path to it should be filled in `Appfile`
* check that `keystore.properties` file has all fields filled in

**Main lanes**
* `beta`
* `internal`
* `release`

**Prepare store presence**
* photos
* other details & texts
* review audience & other settings
* check available privacy policy docs