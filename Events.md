---
title: Events
description: Events
url: /Events
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---

# Events
AdMobAds Cordova library will use the same events for Android as for iOS (the iOS ones are mapped to the Android ones). See [Google Docs](https://developers.google.com/mobile%2Dads%2Dsdk/docs/admob/android/banner#adlistener) for more info.  
    
## onAdLoaded
Called when an ad is received.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType can be `admob.AD_TYPE.BANNER` or `admob.AD_TYPE.INTERSTITIAL`

### Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonadloaded"-->
<div class="code-sample" id="cordovaonadloaded">
    <h4 class="hidden">Javascript</h4>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onAdLoaded, async (ad) => {
    if (ad.adType === window.admob.AD_TYPE.BANNER) {
        await window.admob.createBannerView( { bannerAdId: 'ca-app-pub-3940256099942544/6300978111' });
        await window.admob.showBannerAd();
    }
});
```
</div>
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Platform } from 'ionic-angular';
import { Admob } from '@ionic-native/admob';

@Component({
    selector: 'app-home',
    templateUrl: 'home.page.html',
    styleUrls: ['home.page.scss'],
})
export class HomePage implements OnInit {
    constructor(private admob: Admob, private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        await this.admob.createBannerView( { bannerAdId: 'ca-app-pub-3940256099942544/6300978111' });
        this.admob.onAdLoaded().subscribe((ad) => {
            if (ad.adType === this.admob.AD_TYPE.BANNER) {
                await this.admob.showBannerAd();
            }
        });
    }
}
```
</div>
</div>

### Capacitor
<!--CODE-TABS:["stencil","angular"]ID:"capacitoronadloaded"-->
<div class="code-sample" id="capacitoronadloaded">
<h4 class="hidden">Stencil</h4>
<div class="code stencil hidden">

```typescript
import { Component } from '@stencil/core';
import { Plugins } from '@capacitor/core';
import { AdMobAdsPlugin } from 'admob-capacitor';

@Component({
    tag: 'app-home',
    styleUrl: 'app-home.css',
    shadow: false,
})
export class HomePage {

    private adMobAdsPlugin: AdMobAdsPlugin;

    async componentWillLoad(): Promise<void> {
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        await this.adMobAdsPlugin.createBannerView({
            bannerAdId: 'ca-app-pub-3940256099942544/6300978111',
            autoShowBanner: false,
        });
        this.adMobAdsPlugin.addListener('onAdLoaded', async (ad) => {
            if (ad.adType === 'banner') {
                await this.adMobAdsPlugin.showBannerAd();
            }
        });
    }
}
```
</div>
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Component } from '@angular/core';
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

@Component({
    selector: 'app-home',
    templateUrl: 'home.page.html',
})
export class HomePage implements OnInit {
    constructor() { }

    async ngOnInit(): Promise<void> {
        await AdMobAds.createBannerView({
            bannerAdId: 'ca-app-pub-3940256099942544/6300978111',
            autoShowBanner: false,
        });
        AdMobAds.addListener('onAdLoaded', async (ad) => {
            if (ad.adType === 'banner') {
                await AdMobAds.showBannerAd();
            }
        });
    }
}
```
</div>
</div>

## onAdFailedToLoad
Called when an ad request failed.

* event: JSON object.  
*Example:* `{ adType : "[string]", error : [integer], reason : "[string]" }`
  * adType can be admob.AD_TYPE.BANNER or admob.AD_TYPE.INTERSTITIAL
  * error is the error code and is usually one of the following:
    * AdRequest.ERROR_CODE_INTERNAL_ERROR
    * AdRequest.ERROR_CODE_INVALID_REQUEST
    * AdRequest.ERROR_CODE_NETWORK_ERROR
    * AdRequest.ERROR_CODE_NO_FILL
  * reason is an english string with the reason of the error (for logging purposes).

### Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonadfailedtoload"-->
<div class="code-sample" id="cordovaonadfailedtoload">
    <h4 class="hidden">Javascript</h4>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onAdFailedToLoad, ad => { });
```
</div>
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Platform } from 'ionic-angular';
import { Admob } from '@ionic-native/admob';

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
    styleUrls: ['home.page.scss'],
})
export class HomePage implements OnInit {
    constructor(private admob: Admob, private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        this.admob.onAdFailedToLoad().subscribe(() => { });
    }
}
```
</div>
</div>

### Capacitor
<!--CODE-TABS:["stencil","angular"]ID:"capacitoronadfailedtoload"-->
<div class="code-sample" id="capacitoronadfailedtoload">
<h4 class="hidden">Stencil</h4>
<div class="code stencil hidden">

```typescript
import { Component } from '@stencil/core';
import { Plugins } from '@capacitor/core';
import { AdMobAdsPlugin } from 'admob-capacitor';

@Component({
    tag: 'app-home',
    styleUrl: 'app-home.css',
    shadow: false,
})
export class HomePage {

    private adMobAdsPlugin: AdMobAdsPlugin;

    async componentWillLoad(): Promise<void> {
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        this.adMobAdsPlugin.addListener('onAdFailedToLoad', ad => {});
    }
}
```
</div>
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Admob } from '@ionic-native/admob';
import { Component } from '@angular/core';
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
})
export class HomePage implements OnInit {
    constructor(private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        AdMobAds.addListener('onAdFailedToLoad', ad => {});
    }
}
```
</div>
</div>

## onAdOpened
Called when an ad opens an overlay that covers the screen.
Please note that `onPause` event is raised when an interstitial is shown.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType can be `admob.AD_TYPE.BANNER` or `admob.AD_TYPE.INTERSTITIAL`

### Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonadopened"-->
<div class="code-sample" id="cordovaonadopened">
    <h4 class="hidden">Javascript</h4>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onAdOpened, ad => { });
```
</div>
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Platform } from 'ionic-angular';
import { Admob } from '@ionic-native/admob';

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
    styleUrls: ['home.page.scss'],
})
export class HomePage implements OnInit {
    constructor(private admob: Admob, private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        this.admob.onAdOpened().subscribe(() => { });
    }
}
```
</div>
</div>

### Capacitor
<!--CODE-TABS:["stencil","angular"]ID:"capacitoronadopened"-->
<div class="code-sample" id="capacitoronadopened">
<h4 class="hidden">Stencil</h4>
<div class="code stencil hidden">

```typescript
import { Component } from '@stencil/core';
import { Plugins } from '@capacitor/core';
import { AdMobAdsPlugin } from 'admob-capacitor';

@Component({
    tag: 'app-home',
    styleUrl: 'app-home.css',
    shadow: false,
})
export class HomePage {

    private adMobAdsPlugin: AdMobAdsPlugin;

    async componentWillLoad(): Promise<void> {
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        this.adMobAdsPlugin.addListener('onAdOpened', ad => {});
    }
}
```
</div>
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Admob } from '@ionic-native/admob';
import { Component } from '@angular/core';
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
})
export class HomePage implements OnInit {
    constructor(private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        AdMobAds.addListener('onAdOpened', ad => {});
    }
}
```
</div>
</div>

## onAdClosed
Called when the user is about to return to the application after clicking on an ad.
Please note that `onResume` event is raised when an interstitial is closed.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType can be `admob.AD_TYPE.BANNER` or `admob.AD_TYPE.INTERSTITIAL`

### Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonadclosed"-->
<div class="code-sample" id="cordovaonadclosed">
    <h4 class="hidden">Javascript</h4>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onAdClosed, ad => { });
```
</div>
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Platform } from 'ionic-angular';
import { Admob } from '@ionic-native/admob';

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
    styleUrls: ['home.page.scss'],
})
export class HomePage implements OnInit {
    constructor(private admob: Admob, private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        this.admob.onAdClosed().subscribe(() => { });
    }
}
```
</div>
</div>

### Capacitor
<!--CODE-TABS:["stencil","angular"]ID:"capacitoronadclosed"-->
<div class="code-sample" id="capacitoronadclosed">
<h4 class="hidden">Stencil</h4>
<div class="code stencil hidden">

```typescript
import { Component } from '@stencil/core';
import { Plugins } from '@capacitor/core';
import { AdMobAdsPlugin } from 'admob-capacitor';

@Component({
    tag: 'app-home',
    styleUrl: 'app-home.css',
    shadow: false,
})
export class HomePage {

    private adMobAdsPlugin: AdMobAdsPlugin;

    async componentWillLoad(): Promise<void> {
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        this.adMobAdsPlugin.addListener('onAdClosed', ad => {});
    }
}
```
</div>
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Admob } from '@ionic-native/admob';
import { Component } from '@angular/core';
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
})
export class HomePage implements OnInit {
    constructor(private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        AdMobAds.addListener('onAdClosed', ad => {});
    }
}
```
</div>
</div>

## onAdLeftApplication
Called when the user has clicked an ad and lefts the current application.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType can be `admob.AD_TYPE.BANNER`, `admob.AD_TYPE.INTERSTITIAL` or `admob.AD_TYPE.AD_TYPE_REWARDED`

### Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonadleftapplication"-->
<div class="code-sample" id="cordovaonadleftapplication">
    <h4 class="hidden">Javascript</h4>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onAdLeftApplication, ad => { });
```
</div>
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Platform } from 'ionic-angular';
import { Admob } from '@ionic-native/admob';

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
    styleUrls: ['home.page.scss'],
})
export class HomePage implements OnInit {
    constructor(private admob: Admob, private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        this.admob.onAdLeftApplication().subscribe(() => { });
    }
}
```
</div>
</div>

### Capacitor
<!--CODE-TABS:["stencil","angular"]ID:"capacitoronadleftapplication"-->
<div class="code-sample" id="capacitoronadleftapplication">
<h4 class="hidden">Stencil</h4>
<div class="code stencil hidden">

```typescript
import { Component } from '@stencil/core';
import { Plugins } from '@capacitor/core';
import { AdMobAdsPlugin } from 'admob-capacitor';

@Component({
    tag: 'app-home',
    styleUrl: 'app-home.css',
    shadow: false,
})
export class HomePage {

    private adMobAdsPlugin: AdMobAdsPlugin;

    async componentWillLoad(): Promise<void> {
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        this.adMobAdsPlugin.addListener('onAdLeftApplication', ad => {});
    }
}
```
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Admob } from '@ionic-native/admob';
import { Component } from '@angular/core';
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
})
export class HomePage implements OnInit {
    constructor(private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        AdMobAds.addListener('onAdLeftApplication', ad => {});
    }
}
```
</div>
</div>

## onRewardedAd
Called when the user has earn the reward from a rewarded ad.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType is `admob.AD_TYPE.AD_TYPE_REWARDED`

### Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonrewardedad"-->
<div class="code-sample" id="cordovaonrewardedad">
    <h4 class="hidden">Javascript</h4>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onRewardedAd, ad => { });
```
</div>
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Platform } from 'ionic-angular';
import { Admob } from '@ionic-native/admob';

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
    styleUrls: ['home.page.scss'],
})
export class HomePage implements OnInit {
    constructor(private admob: Admob, private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        this.admob.onRewardedAd().subscribe(() => { });
    }
}
```
</div>
</div>

### Capacitor
<!--CODE-TABS:["stencil","angular"]ID:"capacitoronrewardedad"-->
<div class="code-sample" id="capacitoronrewardedad">
<h4 class="hidden">Stencil</h4>
<div class="code stencil hidden">

```typescript
import { Component } from '@stencil/core';
import { Plugins } from '@capacitor/core';
import { AdMobAdsPlugin } from 'admob-capacitor';

@Component({
    tag: 'app-home',
    styleUrl: 'app-home.css',
    shadow: false,
})
export class HomePage {

    private adMobAdsPlugin: AdMobAdsPlugin;

    async componentWillLoad(): Promise<void> {
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        this.adMobAdsPlugin.addListener('onRewardedAd', ad => {});
    }
}
```
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Admob } from '@ionic-native/admob';
import { Component } from '@angular/core';
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
})
export class HomePage implements OnInit {
    constructor(private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        AdMobAds.addListener('onRewardedAd', ad => {});
    }
}
```
</div>
</div>

## onRewardedAdVideoStarted
Called when the rewarded video ad has started.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType is `admob.AD_TYPE.AD_TYPE_REWARDED`

### Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonrewardedadvideostarted"-->
<div class="code-sample" id="cordovaonrewardedadvideostarted">
    <h4 class="hidden">Javascript</h4>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onRewardedAdVideoStarted, ad => { });
```
</div>
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Platform } from 'ionic-angular';
import { Admob } from '@ionic-native/admob';

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
    styleUrls: ['home.page.scss'],
})
export class HomePage implements OnInit {
    constructor(private admob: Admob, private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        this.admob.onRewardedAdVideoStarted().subscribe(() => { });
    }
}
```
</div>
</div>

### Capacitor
<!--CODE-TABS:["stencil","angular"]ID:"capacitoronrewardedadvideostarted"-->
<div class="code-sample" id="capacitoronrewardedadvideostarted">
<h4 class="hidden">Stencil</h4>
<div class="code stencil hidden">

```typescript
import { Component } from '@stencil/core';
import { Plugins } from '@capacitor/core';
import { AdMobAdsPlugin } from 'admob-capacitor';

@Component({
    tag: 'app-home',
    styleUrl: 'app-home.css',
    shadow: false,
})
export class HomePage {

    private adMobAdsPlugin: AdMobAdsPlugin;

    async componentWillLoad(): Promise<void> {
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        this.adMobAdsPlugin.addListener('onRewardedAdVideoStarted', ad => {});
    }
}
```
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Admob } from '@ionic-native/admob';
import { Component } from '@angular/core';
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
})
export class HomePage implements OnInit {
    constructor(private platform: Platform) { }

    ngOnInit(): Promise<void> {
        AdMobAds.addListener('onRewardedAdVideoStarted', ad => {});
    }
}
```
</div>
</div>

## onRewardedAdVideoCompleted
Called when the rewarded video ad has been completed.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType is `admob.AD_TYPE.AD_TYPE_REWARDED`

### Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonrewardedadvideocompleted"-->
<div class="code-sample" id="cordovaonrewardedadvideocompleted">
    <h4 class="hidden">Javascript</h4>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onRewardedAdVideoCompleted, ad => { });
```
</div>
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Platform } from 'ionic-angular';
import { Admob } from '@ionic-native/admob';

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
    styleUrls: ['home.page.scss'],
})
export class HomePage implements OnInit {
    constructor(private admob: Admob, private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        this.admob.onRewardedAdVideoCompleted().subscribe(() => { });
    }
}
```
</div>
</div>

### Capacitor
<!--CODE-TABS:["stencil","angular"]ID:"capacitoronrewardedadvideocompleted"-->
<div class="code-sample" id="capacitoronrewardedadvideocompleted">
<h4 class="hidden">Stencil</h4>
<div class="code stencil hidden">

```typescript
import { Component } from '@stencil/core';
import { Plugins } from '@capacitor/core';
import { AdMobAdsPlugin } from 'admob-capacitor';

@Component({
    tag: 'app-home',
    styleUrl: 'app-home.css',
    shadow: false,
})
export class HomePage {

    private adMobAdsPlugin: AdMobAdsPlugin;

    async componentWillLoad(): Promise<void> {
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        this.adMobAdsPlugin.addListener('onRewardedAdVideoCompleted', ad => {});
    }
}
```
<h4 class="hidden">Angular</h4>
<div class="code angular hidden">

```typescript
import { Admob } from '@ionic-native/admob';
import { Component } from '@angular/core';
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

@Component({
    selector: 'app-home-page',
    templateUrl: 'home.page.html',
})
export class HomePage implements OnInit {
    constructor(private platform: Platform) { }

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        AdMobAds.addListener('onRewardedAdVideoCompleted', ad => {});
    }
}
```
</div>
</div>