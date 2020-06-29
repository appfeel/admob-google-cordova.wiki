# First steps

## Android & iOS mobile apps
When working on an android or ios device, keep in mind that the plugin will be available only after `deviceready` event.
The plugin is accessible from window object: `window.admob`.<br>

The ad ids used in the example code are should be used only for development and test purposes. If you do not replace them with your own ones, please ensure to always use the [isTest option](./setOptions#admoboptions) set to `true`.
<!--CODE-TABS:["javascript","angular"]ID:"cordovafirststeps"-->
<div class="code-sample" id="cordovafirststeps">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
async function onDeviceReady() {
    await admob.createBannerView({
        bannerAdId: 'ca-app-pub-3940256099942544/6300978111',
    });
}

document.addEventListener('deviceready', this.onDeviceReady, false);
```
</div>
<h3 class="hidden">Angular</h3>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Platform } from 'ionic-angular';
import { Admob } from '@ionic-native/admob/ngx';

@Component({
    selector: 'app-home',
    templateUrl: 'home.page.html',
})
export class HomePage implements OnInit {
    constructor(private admob: Admob, private platform: Platform) { }

    async ngOnInit() {
        await this.platform.ready();
        await this.admob.createBannerView({
            bannerAdId: 'ca-app-pub-3940256099942544/6300978111',
        });
    }
}
```
</div>
</div>

*Angular* is referring to Angular v2 version and newer. For AngularJS (Angular v1) see [this example](./Angular.js,%20Ionic%20apps)


## Web browser
If you are using a browser platform, the plugin will be available in the `window` object. Note that the `deviceready` event will not be fired in browsers and the plugin will be immediately available after page has loaded.

In browser <a href="https://support.google.com/adsense/answer/7328564" target="_blank">AdSense</a> will be used instead of <a href="https://support.google.com/admob/answer/7356219" target="_blank">AdMob</a>. Make sure to properly configure it:

<!--CODE-TABS:["javascript","angular"]ID:"cordovasetup"-->
<div class="code-sample" id="cordovasetup">
<h3 class="hidden">Javascript</h3>
<div class="code javascript hidden">

```typescript
async function initAds() {
    var options = {
            publisherId: 'ca-app-pub-XXXXXXXXXXXXXXXX', // AdSense
            adSlot: 'BBBBBBBBBB', // AdSense
        };
    var admob = window.admob;
    await admob.createBannerView(options);
}
initAds();
```
</div>
<h3 class="hidden">Angular</h3>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Platform } from 'ionic-angular';
import { Admob } from '@ionic-native/admob/ngx';

@Component({
    selector: 'app-home',
    templateUrl: 'home.html',
})
export class HomePage implements OnInit {

    private admob: Admob;

    constructor(private platform: Platform) { }

    async ngOnInit() {
        const cordovaWindow = window as any;
        this.admob = cordovaWindow.admob as Admob;

        const options = {
            publisherId: 'ca-app-pub-XXXXXXXXXXXXXXXX', // AdSense
            adSlot: 'BBBBBBBBBB', // AdSense
        };
        await this.admob.createBannerView(options);
    }
}
```
</div>
</div>
