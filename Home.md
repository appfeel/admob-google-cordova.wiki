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
Welcome to Google AdMob plugin. This plugin allows you to **monetize** your Capacitor, Cordova, Phonegap, Intel XDK or Ionic apps with AdMob ads, using latest Google AdMob SDK.

With this plugin you can show AdMob ads as easy as:

```typescript
admob.setOptions({
    publisherId: "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
    interstitialAdId: "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII"
});
admob.createBannerView();
admob.requestInterstitialAd();
admob.requestRewardedAd();
```

![Integrate cordova admob plugin](https://github.com/appfeel/admob-google-cordova/wiki/demo/integrate-admob-cordova.gif)

---
## Platform SDK supported ##

* **iOS**: using latest AdMob SDK for iOS (via CocoaPods)
* **Android**: using latest Google Play Service for Android (via gradle)

---
## Demo projects: ##
- [Intel XDK](https://github.com/appfeel/admob%2Dgoogle%2Dxdk)
- [Cordova/PhoneGap CLI](https://github.com/appfeel/admob%2Dgoogle%2Ddemo)
- [PhoneGap Build](https://github.com/appfeel/admob-phonegap%2Dbuild%2Ddemo)

---
You can support this project by sharing 2% Ad traffic (it's not mandatory: if you are unwilling to share, please fork and remove the donation code).

Love the project? Wanna buy me a coffee (or a beer :D)? [Click here](https://www.paypal.com/cgi%2Dbin/webscr?cmd=_s%2Dxclick&hosted_button_id=ELWJTK68B9A54&item_name=AppFeel+admob+for+cordova&item_number=com%2eadmob%2egoogle)

## Source code ##
Check here the source code for the [cordova plugin](https://github.com/appfeel/admob%2Dgoogle%2Dcordova), and the [capacitor plugin](https://github.com/appfeel/admob%2Dcapacitor).

## Docs and Wiki ##
<!--TODO: change https://api.control-live.bitgenoma.com/ for the real domain -->
Check our plugin docs at [github wiki](https://github.com/appfeel/admob%2Dgoogle%2Dcordova/wiki) and [AdMobAds Plugin website](https://api.control%2Dlive.bitgenoma.com/).