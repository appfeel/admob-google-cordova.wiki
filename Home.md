---
title: Google AdMob Plugin for Capacitor & Cordova
description: Google AdMob Plugin for Capacitor & Cordova
url: /Home
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---
Welcome to Google AdMob Cordova and Phonegap plugin. This plugin allows you to **monetize** your Cordova, Phonegap, Intel XDK or Ionic apps with AdMob ads, using latest Google AdMob SDK.

With this plugin you can show AdMob ads as easy as:

    admob.createBannerView({publisherId: "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB"});

Or

```javascript
    admob.requestInterstitialAd({
      publisherId: "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
      interstitialAdId: "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII"
    });
````

![Integrate cordova admob plugin](https://github.com/appfeel/admob-google-cordova/wiki/demo/integrate-admob-cordova.gif)

---
## Platform SDK supported ##

* iOS, using AdMob SDK for iOS, v7.13.1
* Android, using latest Google Play Service for Android (via gradle)

---
## Demo projects: ##
- [Intel XDK](https://github.com/appfeel/admob-google-xdk)
- [Cordova/PhoneGap CLI](https://github.com/appfeel/admob-google-demo)
- [PhoneGap Build](https://github.com/appfeel/admob-phonegap-build-demo)

---
You can support this project by sharing 2% Ad traffic (it's not mandatory: if you are unwilling to share, please fork and remove the donation code).

Love the project? Wanna buy me a coffee (or a beer :D)? [Click here](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ELWJTK68B9A54&item_name=AppFeel+admob+for+cordova&item_number=com%2eadmob%2egoogle)