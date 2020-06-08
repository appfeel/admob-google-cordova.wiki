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
AdMobAds Cordova library will use the same events for Android as for iOS (the iOS ones are mapped to the Android ones). See [Google Docs](https://developers.google.com/mobile%2Dads%2Dsdk/docs/admob/android/banner#adlistener) for more info.  
    
# onAdLoaded #
Called when an ad is received.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType can be `admob.AD_TYPE.BANNER` or `admob.AD_TYPE.INTERSTITIAL`

## Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonadloaded"-->
<div class="code-sample" id="cordovaonadloaded">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onAdLoaded, (ad) => {
    if (ad.adType === window.admob.AD_TYPE.BANNER) {
        window.admob.showBannerAd();
    }
});
```
</div>
<h3 class="hidden">Angular</h3>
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
        this.admob.onAdLoaded().subscribe((ad) => {
            if (ad.adType === this.admob.AD_TYPE.BANNER) {
                this.admob.showBannerAd();
            }
        });
    }
}
```
</div>
</div>

## Capacitor
<!--CODE-TABS:["javascript","angular"]ID:"capacitoronadloaded"-->
<div class="code-sample" id="capacitoronadloaded">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

document.addEventListener('deviceready', this.onDeviceReady(), false);

function onDeviceReady() { 
    AdMobAds.addListener('onAdLoaded', ad => {
        if (ad.adType === AdMobAds.AD_TYPE.BANNER) {
            AdMobAds.showBannerAd();
        }
    });
}
```
</div>
<h3 class="hidden">Angular</h3>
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
export class HomePage {
    constructor() {
        document.addEventListener('deviceready', this.onDeviceReady.bind(this), false);
    }

    onDeviceReady() {
        AdMobAds.addListener('onAdLoaded', (ad) => {
            if (ad.adType === AdMobAds.AD_TYPE.BANNER) {
                AdMobAds.showBannerAd();
            }
        });
    }
}
```
</div>
</div>

# onAdFailedToLoad #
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

## Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonadfailedtoload"-->
<div class="code-sample" id="cordovaonadfailedtoload">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onAdFailedToLoad, event => { });
```
</div>
<h3 class="hidden">Angular</h3>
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

## Capacitor
<!--CODE-TABS:["javascript","angular"]ID:"capacitoronadfailedtoload"-->
<div class="code-sample" id="capacitoronadfailedtoload">
<h3 class="hidden">Javascript</h3>
  <div class="code javascript hidden">

```typescript
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

document.addEventListener('deviceready', this.onDeviceReady(), false);

function onDeviceReady() { 
    AdMobAds.addListener('onAdFailedToLoad', event => { });
}
```
</div>
<h3 class="hidden">Angular</h3>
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
export class HomePage {
    constructor() {
        document.addEventListener('deviceready', this.onDeviceReady.bind(this), false);
    }

    onDeviceReady() {
        AdMobAds.addListener('onAdFailedToLoad', event => {});
    }
}
```
</div>
</div>

# onAdOpened #
Called when an ad opens an overlay that covers the screen.
Please note that `onPause` event is raised when an interstitial is shown.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType can be `admob.AD_TYPE.BANNER` or `admob.AD_TYPE.INTERSTITIAL`

## Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonadopened"-->
<div class="code-sample" id="cordovaonadopened">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onAdOpened, event => { });
```
</div>
<h3 class="hidden">Angular</h3>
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

## Capacitor
<!--CODE-TABS:["javascript","angular"]ID:"capacitoronadopened"-->
<div class="code-sample" id="capacitoronadopened">
<h3 class="hidden">Javascript</h3>
  <div class="code javascript hidden">

```typescript
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

document.addEventListener('deviceready', this.onDeviceReady(), false);

function onDeviceReady() { 
    AdMobAds.addListener('onAdOpened', event => { });
}
```
</div>
<h3 class="hidden">Angular</h3>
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
export class HomePage {
    constructor() {
        document.addEventListener('deviceready', this.onDeviceReady.bind(this), false);
    }

    onDeviceReady() {
        AdMobAds.addListener('onAdOpened', event => {});
    }
}
```
</div>
</div>

# onAdClosed #
Called when the user is about to return to the application after clicking on an ad.
Please note that `onResume` event is raised when an interstitial is closed.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType can be `admob.AD_TYPE.BANNER` or `admob.AD_TYPE.INTERSTITIAL`

## Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonadclosed"-->
<div class="code-sample" id="cordovaonadclosed">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onAdClosed, event => { });
```
</div>
<h3 class="hidden">Angular</h3>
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

## Capacitor
<!--CODE-TABS:["javascript","angular"]ID:"capacitoronadclosed"-->
<div class="code-sample" id="capacitoronadclosed">
<h3 class="hidden">Javascript</h3>
  <div class="code javascript hidden">

```typescript
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

document.addEventListener('deviceready', this.onDeviceReady(), false);

function onDeviceReady() { 
    AdMobAds.addListener('onAdClosed', event => { });
}
```
</div>
<h3 class="hidden">Angular</h3>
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
export class HomePage {
    constructor() {
        document.addEventListener('deviceready', this.onDeviceReady.bind(this), false);
    }

    onDeviceReady() {
        AdMobAds.addListener('onAdClosed', event => {});
    }
}
```
</div>
</div>

# onAdLeftApplication #
Called when the user has clicked an ad and lefts the current application.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType can be `admob.AD_TYPE.BANNER`, `admob.AD_TYPE.INTERSTITIAL` or `admob.AD_TYPE.AD_TYPE_REWARDED`

## Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonadleftapplication"-->
<div class="code-sample" id="cordovaonadleftapplication">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onAdLeftApplication, event => { });
```
</div>
<h3 class="hidden">Angular</h3>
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

## Capacitor
<!--CODE-TABS:["javascript","angular"]ID:"capacitoronadleftapplication"-->
<div class="code-sample" id="capacitoronadleftapplication">
<h3 class="hidden">Javascript</h3>
  <div class="code javascript hidden">

```typescript
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

document.addEventListener('deviceready', this.onDeviceReady(), false);

function onDeviceReady() { 
    AdMobAds.addListener('onAdLeftApplication', event => { });
}
```
</div>
<h3 class="hidden">Angular</h3>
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
export class HomePage {
    constructor() {
        document.addEventListener('deviceready', this.onDeviceReady.bind(this), false);
    }

    onDeviceReady() {
        AdMobAds.addListener('onAdLeftApplication', event => {});
    }
}
```
</div>
</div>

# onRewardedAd #
Called when the user has earn the reward from a rewarded ad.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType is `admob.AD_TYPE.AD_TYPE_REWARDED`

## Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonrewardedad"-->
<div class="code-sample" id="cordovaonrewardedad">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onRewardedAd, event => { });
```
</div>
<h3 class="hidden">Angular</h3>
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

## Capacitor
<!--CODE-TABS:["javascript","angular"]ID:"capacitoronrewardedad"-->
<div class="code-sample" id="capacitoronrewardedad">
<h3 class="hidden">Javascript</h3>
  <div class="code javascript hidden">

```typescript
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

document.addEventListener('deviceready', this.onDeviceReady(), false);

function onDeviceReady() { 
    AdMobAds.addListener('onRewardedAd', event => { });
}
```
</div>
<h3 class="hidden">Angular</h3>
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
export class HomePage {
    constructor() {
        document.addEventListener('deviceready', this.onDeviceReady.bind(this), false);
    }

    onDeviceReady() {
        AdMobAds.addListener('onRewardedAd', event => {});
    }
}
```
</div>
</div>

# onRewardedAdVideoStarted #
Called when the rewarded video ad has started.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType is `admob.AD_TYPE.AD_TYPE_REWARDED`

## Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonrewardedadvideostarted"-->
<div class="code-sample" id="cordovaonrewardedadvideostarted">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onRewardedAdVideoStarted, event => { });
```
</div>
<h3 class="hidden">Angular</h3>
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

## Capacitor
<!--CODE-TABS:["javascript","angular"]ID:"capacitoronrewardedadvideostarted"-->
<div class="code-sample" id="capacitoronrewardedadvideostarted">
<h3 class="hidden">Javascript</h3>
  <div class="code javascript hidden">

```typescript
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

document.addEventListener('deviceready', this.onDeviceReady(), false);

function onDeviceReady() { 
    AdMobAds.addListener('onRewardedAdVideoStarted', event => { });
}
```
</div>
<h3 class="hidden">Angular</h3>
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
export class HomePage {
    constructor() {
        document.addEventListener('deviceready', this.onDeviceReady.bind(this), false);
    }

    onDeviceReady() {
        AdMobAds.addListener('onRewardedAdVideoStarted', event => {});
    }
}
```
</div>
</div>

# onRewardedAdVideoCompleted #
Called when the rewarded video ad has been completed.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType is `admob.AD_TYPE.AD_TYPE_REWARDED`

## Cordova
<!--CODE-TABS:["javascript","angular"]ID:"cordovaonrewardedadvideocompleted"-->
<div class="code-sample" id="cordovaonrewardedadvideocompleted">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
document.addEventListener(window.admob.events.onRewardedAdVideoCompleted, event => { });
```
</div>
<h3 class="hidden">Angular</h3>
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

## Capacitor
<!--CODE-TABS:["javascript","angular"]ID:"capacitoronrewardedadvideocompleted"-->
<div class="code-sample" id="capacitoronrewardedadvideocompleted">
<h3 class="hidden">Javascript</h3>
  <div class="code javascript hidden">

```typescript
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

document.addEventListener('deviceready', this.onDeviceReady(), false);

function onDeviceReady() { 
    AdMobAds.addListener('onRewardedAdVideoCompleted', event => { });
}
```
</div>
<h3 class="hidden">Angular</h3>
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
export class HomePage {
    constructor() {
        document.addEventListener('deviceready', this.onDeviceReady.bind(this), false);
    }

    onDeviceReady() {
        AdMobAds.addListener('onRewardedAdVideoCompleted', event => {});
    }
}
```
</div>
</div>