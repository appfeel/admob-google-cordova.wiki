---
title: AdMob complete example code
description: AdMob complete example code
url: /complete-example-code
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---
Note that in case we are working on a device platform (Android, IOS...) admob ads are configured inside `onDeviceReady()`. This is because only after device ready the AdMob Cordova plugin will be working.

# Cordova #
<!--CODE-TABS:["javascript","angular"]ID:"cordovacompleteexamplecode"-->
<div class="code-sample" id="cordovacompleteexamplecode">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
var admob = window.admob;
var isDevice = true;
var adIds = {
    ios : {
        banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
        interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII",
    },
    android : {
        banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
        interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII",
    },
    web : {
        banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
        interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII",
    }
};

function setIsDevice() {
    var admobid;
    if (/(android)/i.test(navigator.userAgent)){
        admobid = adIds.android;
    } else if(/iPad|iPhone|iPod/i.test(navigator.userAgent)) {
        admobid = adIds.ios;
    } else {
        admobid = adIds.web;
        isDevice = false;
    }
}

function initAds() {
    admob.setOptions({
        bannerId:      admobid.banner,
        interstitialAdId: admobid.interstitial,
        tappxIdiOS:       "/XXXXXXXXX/Pub-XXXX-iOS-IIII",
        tappxIdAndroid:   "/XXXXXXXXX/Pub-XXXX-Android-AAAA",
        tappxShare:       0.5
    });
    registerAdEvents();
}

function onAdLoaded(e) {
    if (e.adType === admob.AD_TYPE.INTERSTITIAL) {
        admob.showInterstitialAd();
        showNextInterstitial = setTimeout(function() {
            admob.requestInterstitialAd();
        }, 2 * 60 * 1000); // 2 minutes
    }
}

// optional, in case respond to events
function registerAdEvents() {
    document.addEventListener(admob.events.onAdLoaded, onAdLoaded);
    document.addEventListener(admob.events.onAdFailedToLoad, function (event) {});
    document.addEventListener(admob.events.onAdOpened, function (event) {});
    document.addEventListener(admob.events.onAdClosed, function (event) {});
}
    
function onDeviceReady() {
    document.removeEventListener('deviceready', onDeviceReady, false);
    if (admob) {
        initAds();
        // display a banner at startup
        admob.createBannerView();
        // request an interstitial
        admob.requestInterstitialAd();
    } else {
        alert('AdMobAds plugin not ready');
    }
}

setIsDevice();
if (isDevice) {
    document.addEventListener("deviceready", onDeviceReady, false);
} else {
    onDeviceReady();
}
```
</div>
<h3 class="hidden">Angular</h3>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Plugins, registerWebPlugin } from '@capacitor/core';
import { Platform } from '@ionic/angular';
import { Admob } from '@ionic-native/admob';

@Component({
    selector: 'app-home',
    templateUrl: 'home.page.html',
})
export class HomePage implements OnInit {

    private adMobAdsPlugin: AdMobAdsPlugin | any;
    private device: any;
    private currentAdIds: any;
    private adIds = {
        ios: {
            banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
            interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII",
        },
        android: {
            banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
            interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII",
        },
        web: {
            banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
            interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII",
        }
    };

    constructor(
        private platform: Platform,
        private admob: Admob,
    ) { }

    async ngOnInit() {
        if (this.platform.is('ios')) {
            this.isDevice = true;
            this.currentAdIds = adIds.ios;
        } else if (this.platform.is('android')) {
            this.isDevice = true;
            this.currentAdIds = adIds.android;
        } else {
            this.isDevice = false;
            this.currentAdIds = adIds.web;
        }
        if (this.isDevice) {
            document.addEventListener('deviceready', async () => await this.showBanner(), false);
        } else {
            await this.showBanner();
        }
    }

    async showBanner() {
        const options = {
            isTesting: true,
            bannerAdId: this.currentAdIds.banner,
            interstitialAdId: this.currentAdIds.banner,
            isBannerAutoShow: true,
            isInterstitialAutoShow: true,
        };
        await this.admob.createBannerView(options);
        await this.admob.requestInterstitialAd(options);
    }
}
```
</div>
</div>

# Capacitor
<!--CODE-TABS:["javascript","angular"]ID:"capacitorcompleteexamplecode"-->
<div class="code-sample" id="capacitorcompleteexamplecode">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
import { Plugins, registerWebPlugin } from '@capacitor/core';
import { AdMobAds } from 'admob-capacitor';

var admob;
var isDevice = true;
var adIds = {
    ios : {
        banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
        interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII",
    },
    android : {
        banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
        interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII",
    },
    web : {
        banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
        interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII",
    }
};

function setIsDevice() {
    var admobid;
    if (/(android)/i.test(navigator.userAgent)){
        admobid = adIds.android;
    } else if(/iPad|iPhone|iPod/i.test(navigator.userAgent)) {
        admobid = adIds.ios;
    } else {
        admobid = adIds.web;
        isDevice = false;
    }
}

function initAds() {
    admob.setOptions({
        bannerId:      admobid.banner,
        interstitialAdId: admobid.interstitial,
        tappxIdiOS:       "/XXXXXXXXX/Pub-XXXX-iOS-IIII",
        tappxIdAndroid:   "/XXXXXXXXX/Pub-XXXX-Android-AAAA",
        tappxShare:       0.5
    });
    registerAdEvents();
}

function onAdLoaded(e) {
    if (e.adType === admob.AD_TYPE.INTERSTITIAL) {
        admob.showInterstitialAd();
        showNextInterstitial = setTimeout(function() {
            admob.requestInterstitialAd();
        }, 2 * 60 * 1000); // 2 minutes
    }
}

// optional, in case respond to events
function registerAdEvents() {
    document.addEventListener(admob.events.onAdLoaded, onAdLoaded);
}
    
function onDeviceReady() {
    document.removeEventListener('deviceready', onDeviceReady, false);
    initAds();
    // display a banner at startup
    admob.createBannerView();
    // request an interstitial
    admob.requestInterstitialAd();
}

setIsDevice();
if (isDevice) {
    admob = Plugins.AdMobAds;
    document.addEventListener("deviceready", onDeviceReady, false);
} else {
    registerWebPlugin(AdMobAds);
    admob = Plugins.AdMobAds;
    onDeviceReady();
}
```
</div>
<h3 class="hidden">Angular</h3>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Plugins, registerWebPlugin } from '@capacitor/core';
import { Platform } from '@ionic/angular';
import { AdMobAdsPlugin, AdMobAds } from 'admob-capacitor';

@Component({
    selector: 'app-home',
    templateUrl: 'home.page.html',
})
export class HomePage implements OnInit {

    private adMobAdsPlugin: AdMobAdsPlugin | any;
    private device: any;
    private currentAdIds: any;
    private adIds = {
        ios: {
            banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
            interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII",
        },
        android: {
            banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
            interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII",
        },
        web: {
            banner : "ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB",
            interstitial : "ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII",
        }
    };

    constructor(private platform: Platform) { }

    async ngOnInit() {
        if (this.platform.is('ios')) {
            this.isDevice = true;
            this.currentAdIds = adIds.ios;
        } else if (this.platform.is('android')) {
            this.isDevice = true;
            this.currentAdIds = adIds.android;
        } else {
            this.isDevice = false;
            this.currentAdIds = adIds.web;
        }
        if (this.isDevice) {
            this.adMobAdsPlugin = Plugins.AdMobAds;
            document.addEventListener('deviceready', async () => await this.showBanner(), false);
        } else {
            registerWebPlugin(AdMobAds);
            this.adMobAdsPlugin = Plugins.AdMobAds;
            await this.showBanner();
        }
    }

    async showBanner() {
        const options = {
            isTesting: true,
            bannerAdId: this.currentAdIds.banner,
            interstitialAdId: this.currentAdIds.banner,
            isBannerAutoShow: true,
            isInterstitialAutoShow: true,
        };
        await this.adMobAdsPlugin.createBannerView(options);
        await this.adMobAdsPlugin.requestInterstitialAd(options);
    }
}
```
</div>
</div>