This page reference this issue: https://github.com/ApplETS/Notre-Dame/issues/271. There is currently three build flavors that has been constructed for the app.

- Production (prod)
- Bêta (beta)
- Development (dev)

### Production (prod)
<img src="https://user-images.githubusercontent.com/25663435/141319346-727b9ea6-396c-4091-9264-4b7f74e9087b.png" width="150" align="right" />

<br clear="left"/>

This build flavor, should be the one used to deploy in production the app. It's the standard flavor and it's the one that is downloaded from the store by default.

The App icon is the default one for ÉTSMobile.
<br/>
<br/>

### Bêta (beta)
<img src="https://user-images.githubusercontent.com/22211097/141225611-2b291871-dca5-4750-acec-ca79a8b90e24.jpg" width="150" align="left" />

<br clear="right"/>

This build flavors will be used to host the beta application program from the app store and play store. Its main purpose is to specify to the user that they are using the beta build.

Also, the package id should be the same as the one for prod. This is to prevent user to have the two version at the same time. (ca.etsmtl.applets.etsmobile)
<br/>
<br/>

### Development (dev)
<img src="https://user-images.githubusercontent.com/25663435/141318913-6c4faab1-e895-493b-83cd-27fe68107920.png" width="150" align="right" />

<br clear="left"/>

This is the development flavor for ÉTSMobile. The purpose is to have a dedicated app for the dev team to prevent collisions over with the stable build in production.

The package id will be different from the main app to allow the two app to coexist.
(ca.etsmtl.applets.etsmobile.dev)

<br/>
<br/>

## How it was made
:warning: Incomplete section :warning:

### Creating the flavors - Android


### Creating the flavors - iOS

### App Icons
To generate the icons, The package the `flutter_launcher_icons: ^0.9.2` and following [this segment](https://pub.dev/packages/flutter_launcher_icons#flavor-support), three files were created against each flavor.

The command `flutter pub run flutter_launcher_icons:main` was then ran to generate every image in the right iOS and android directories.
