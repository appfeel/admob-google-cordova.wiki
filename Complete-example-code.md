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

# Example code
## Cordova
Note that in case we are working on a device platform (Android, IOS...) admob ads are configured inside `onDeviceReady()`. This is because only after device ready the AdMob Cordova plugin will be working.
<!--CODE-TABS:["javascript","angular"]ID:"cordovacompleteexamplecode"-->
<div class="code-sample" id="cordovacompleteexamplecode">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
var admob = window.admob;
var admobid;
var adIds = {
    ios: {
        bannerAdId: 'ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB',
    },
    android: {
        bannerAdId: 'ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB',
    },
    web: {
        publisherId: 'ca-app-pub-XXXXXXXXXXXXXXXX', // AdSense
        adSlot: 'BBBBBBBBBB', // AdSense
    }
};

function getOptions() {
    if (/android/i.test(navigator.userAgent)) {
        return adIds.android;
    } else if (/iPad|iPhone|iPod/i.test(navigator.userAgent)) {
        return adIds.ios;
    } else {
        // Running on a web browser
        return adIds.web;
    }
}

async function onDeviceReady() {
    document.removeEventListener('deviceready', onDeviceReady, false);
    if (admob) {
        try {
            await admob.setOptions(getOptions());
            // display a banner at startup
            await admob.createBannerView();
        } catch (err) {
            console.log('admob error', err);
        }
    } else {
        alert('AdMobAds plugin is not ready');
    }
}

async function initAds() {
    if (/android|iPad|iPhone|iPod/i.test(navigator.userAgent)) {
        document.addEventListener('deviceready', onDeviceReady, false);
    } else {
        onDeviceReady();
    }
}

initAds();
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

    private adMobAdsPlugin: AdMobAdsPlugin;
    private currentAdIds: any;
    private adIds = {
        ios: {
            banner: 'ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB',
            interstitialAdId: 'ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII',
        },
        android: {
            banner: 'ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB',
            interstitialAdId: 'ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII',
        },
        web: {
            banner: 'ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB',
            interstitialAdId: 'ca-app-pub-XXXXXXXXXXXXXXXX/IIIIIIIIII',
        }
    };

    constructor(
        private platform: Platform,
        private admob: Admob,
    ) { }

    async ngOnInit() {
        await this.platform.ready();

        // Select corresponding ads configuration depending on platform
        if (this.platform.is('ios')) {
            this.currentAdIds = adIds.ios;
        } else if (this.platform.is('android')) {
            this.currentAdIds = adIds.android;
        } else {
            this.currentAdIds = adIds.web;
        }

        await this.showBanner();
    }

    async showBanner() {
        const options = {
            bannerAdId: this.currentAdIds.banner,
            interstitialAdId: this.currentAdIds.interstitialAdId,
        };
        await this.admob.createBannerView(options);
        await this.admob.requestInterstitialAd(options);
    }
}
```
</div>
</div>

## Capacitor
<!--CODE-TABS:["stencil","angular","react"]ID:"capacitorcompleteexamplecode"-->
<div class="code-sample" id="capacitorcompleteexamplecode">
<h3 class="hidden">Stencil</h3>
<div class="code stencil hidden">

```typescript
import { Component } from '@stencil/core';
import { Plugins, registerWebPlugin } from '@capacitor/core';
import { AdMobAds, AdMobAdsPlugin, IAdMobAdsOptions, IAdMobAdsWebOptions } from 'admob-capacitor';

@Component({
    tag: 'app-home',
    styleUrl: 'app-home.css',
    shadow: false,
})
export class HomePage {

    private adMobAdsPlugin: AdMobAdsPlugin;
    private adIds = {
        ios: {
            bannerAdId: 'ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB', // AdMob
        },
        android: {
            bannerAdId: 'ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB', // AdMob
        },
        web: {
            publisherId: 'ca-pub-XXXXXXXXXXXXXXXX', // AdSense
            adSlot: 'BBBBBBBBBB', // AdSense
        }
    };

    getOptions() {
        if (/android/i.test(navigator.userAgent)) {
            return this.adIds.android;
        } else if (/iPad|iPhone|iPod/i.test(navigator.userAgent)) {
            return this.adIds.ios;
        } else {
            // Running on a web browser
            return this.adIds.web;
        }
    }

    getIsDevice() {
        return /android|iPad|iPhone|iPod/i.test(navigator.userAgent);
    }

    async componentWillLoad() {
        const options: IAdMobAdsOptions | IAdMobAdsWebOptions = this.getOptions();
        if (!this.getIsDevice()) {
            registerWebPlugin(AdMobAds);
        }
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        try {
            await this.adMobAdsPlugin.setOptions(options);
            await this.adMobAdsPlugin.createBannerView();
            await this.adMobAdsPlugin.showBannerAd({ show: true });
        } catch (err) {
            console.log('creating banner error', err);
        }
    }
}
```
</div>
<h3 class="hidden">Angular</h3>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Plugins, registerWebPlugin } from '@capacitor/core';
import { Platform } from '@ionic/angular';
import { AdMobAds, AdMobAdsPlugin, IAdMobAdsOptions, IAdMobAdsWebOptions } from 'admob-capacitor';

@Component({
    selector: 'app-home',
    templateUrl: 'home.html',
})
export class HomePage implements OnInit {

    private adMobAdsPlugin: AdMobAdsPlugin;
    private adIds = {
        ios: {
            bannerAdId: 'ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB', // AdMob
        },
        android: {
            bannerAdId: 'ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB', // AdMob
        },
        web: {
            publisherId: 'ca-pub-XXXXXXXXXXXXXXXX', // AdSense
            adSlot: 'BBBBBBBBBB', // AdSense
        }
    };

    constructor(private platform: Platform) { }

    async getOptions() {
        await this.platform.ready();
        if (this.platform.is('android')) {
            return this.adIds.android;
        } else if (this.platform.is('ios')) {
            return this.adIds.ios;
        } else {
            // Running on a web browser
            return this.adIds.web;
        }
    }

    getIsDevice() {
        return this.platform.is('android') || this.platform.is('ios');
    }

    async ngOnInit() {
        const options: IAdMobAdsOptions | IAdMobAdsWebOptions = await this.getOptions();
        if (!this.getIsDevice()) {
            registerWebPlugin(AdMobAds);
        }
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        try {
            await this.adMobAdsPlugin.setOptions(options);
            await this.adMobAdsPlugin.createBannerView();
            await this.adMobAdsPlugin.showBannerAd({ show: true });
        } catch (err) {
            console.log('creating banner error', err);
        }
    }
}
```
</div>
<h3 class="hidden">React</h3>
<div class="code react hidden">

```typescript
import React, { Component } from 'react';
import { AdMobAdsPlugin, AdMobAds, IAdMobAdsOptions, IAdMobAdsWebOptions } from 'admob-capacitor';
import { Plugins, registerWebPlugin } from '@capacitor/core';

export default class HomePage extends Component {

    private adMobAdsPlugin: AdMobAdsPlugin;
    private adIds = {
        ios: {
            bannerAdId: 'ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB', // AdMob
        },
        android: {
            bannerAdId: 'ca-app-pub-XXXXXXXXXXXXXXXX/BBBBBBBBBB', // AdMob
        },
        web: {
            publisherId: 'ca-pub-XXXXXXXXXXXXXXXX', // AdSense
            adSlot: 'BBBBBBBBBB', // AdSense
        }
    };

    constructor(props: any) {
        super(props);
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
    }

    getOptions() {
        if (/android/i.test(navigator.userAgent)) {
            return this.adIds.android;
        } else if (/iPad|iPhone|iPod/i.test(navigator.userAgent)) {
            return this.adIds.ios;
        } else {
            // Running on a web browser
            return this.adIds.web;
        }
    }
    
    getIsDevice() {
        return /android|iPad|iPhone|iPod/i.test(navigator.userAgent);
    }

    async componentDidMount() {
        const options: IAdMobAdsOptions | IAdMobAdsWebOptions = this.getOptions();
        if (!this.getIsDevice()) {
            registerWebPlugin(AdMobAds);
            this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        }
        try {
            await this.adMobAdsPlugin.setOptions(options);
            await this.adMobAdsPlugin.createBannerView();
            await this.adMobAdsPlugin.showBannerAd({ show: true });
        } catch (err) {
            console.log('creating banner error', err);
        }
    }

    render() {
        return 'your page content';
    }
}
```
</div>
</div>
