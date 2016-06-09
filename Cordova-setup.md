
## Cordova setup

### iOS

For building app for iOS you should install *Xcode* on your Mac.

For detailed info please reference to [iOS setup guide](https://cordova.apache.org/docs/en/4.0.0/guide/platforms/ios/)

### building application
* ``` npm run build:cordova ios ``` build native ios application with cordova

### deploy

#### emulator
* ``` npm run emulate:cordova ios ``` emulate native ios application with cordova.

#### device
1. build project with ``` npm run build:cordova ios ```,
2. open **platforms/TravelAndHelp.xcodeproj** file in *XCode*  install ``` npm i ios-deply -g  ``` to deploy on iphone
3. press deploy app to connected device, then enter your appleId where needed
4. make sure that your app is deployed to device
5. allow app run in ios device settings -> general -> device managing -> allow to run TravelAndHelp app from developer by <your_apple_id>

* ``` npm run cordova:device ios``` after previous steps you done, you can simply deploy app on device (required ios-deploy npm package ``` npm i ios-deploy -g```)

### Android

For building app for *Android* you should install android sdk manager
and install folowing components:
- tools
- build-tools-23.0.2
- android-23 (sdk)

For detailed info please reference to [Android setup guide](https://cordova.apache.org/docs/en/4.0.0/guide/platforms/android/)

### building application
* ``` npm run build:cordova android ``` build native android application with cordova

### deploy

#### emulator
* ``` npm run emulate:cordova android ``` emulate native android application with cordova to emulator.

#### device
* ``` npm run cordova:device android``` deploy app on device


## Debugging Cordova app
* [Debugging iOS PhoneGap Apps with Safari's Web Inspector](http://phonegap-tips.com/articles/debugging-ios-phonegap-apps-with-safaris-web-inspector.html)