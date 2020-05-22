---
title: Show interstitial ad
description: Show interstitial ad
url: /show-interstitial-ad
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---
Show an interstitial ad.  

If this method is called before [requestInterstitialAd](https://github.com/appfeel/admob-google-cordova/wiki/requestInterstitialAd), failure callback will be called.
This method must be called when `admob.events.onAdLoaded` event is raised. If there is no ad available it calls fail callback.

```typescript
admob.showInterstitialAd(success, fail);
```

* success: success callback.
* failure: failure callback.

----
**Note:** Interstitials may be shown even if the android app is in background. For this reason it is recommended to stop interstitials and reload them when `onPause` and `onResume` events are detected.
This is an example on how to show interstitials every 2 minutes preventing to show them when the app is in background:


```typescript
var isAppForeground = true;

function onAdLoaded(e) {
    if (isAppForeground) {
    if (e.adType === admob.AD_TYPE.INTERSTITIAL) {
        admob.showInterstitialAd();
    }
    }
}

function onAdClosed(e) {
    if (isAppForeground) {
        if (e.adType === admob.AD_TYPE.INTERSTITIAL) {
            setTimeout(admob.requestInterstitialAd, 1000 * 60 * 2);
        }
    }
}

function onPause() {
    if (isAppForeground) {
        admob.destroyBannerView();
        isAppForeground = false;
    }
}

function onResume() {
    if (!isAppForeground) {
        setTimeout(admob.requestInterstitialAd, 1);
        isAppForeground = true;
    }
}

// optional, in case respond to events
function registerAdEvents() {
    document.addEventListener(admob.events.onAdLoaded, onAdLoaded);
    document.addEventListener(admob.events.onAdClosed, onAdClosed);

    document.addEventListener("pause", onPause, false);
    document.addEventListener("resume", onResume, false);
}

function initAds() {
    if (admob) {
        var adPublisherIds = {
            ios : {
            banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
            interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII"
            },
            android : {
            banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
            interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII"
        }
    };

    var admobid = (/(android)/i.test(navigator.userAgent)) ? adPublisherIds.android : adPublisherIds.ios;

    admob.setOptions({
        publisherId:          admobid.banner,
        interstitialAdId:     admobid.interstitial,
        autoShowInterstitial: false
    });

    registerAdEvents();

    } else {
        alert('AdMobAds plugin not ready');
    }
}

function onDeviceReady() {
    document.removeEventListener('deviceready', onDeviceReady, false);
    initAds();

    // request an interstitial
    admob.requestInterstitialAd();
}

document.addEventListener("deviceready", onDeviceReady, false);
```
