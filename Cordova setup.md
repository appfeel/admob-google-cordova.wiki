# Setup
## Requirements

Make sure you have <a href="https://cordova.apache.org/docs/en/latest/guide/cli/" target="_blank">Cordova</a> properly configured with the corresponding android or ios platform (see the <a href="https://cordova.apache.org/docs/en/latest/guide/cli/#add%2Dplatforms" target="_blank">official docs</a>).

## Cordova CLI

```sh
cordova plugin add cordova-admob
```
*See <a href="http://cordova.apache.org/docs/en/edge/guide_cli_index.md.html#The%20Command%2Dline%20Interface" target="_blank">Cordova CLI (Command-line Interface)</a> docs*

## Phonegap CLI

```sh
phonegap local plugin add cordova-admob
```

## Phonegap puild
To use in <a href="https://build.phonegap.com" target="_blank">Phonegap Build</a>, place the following tag in your `config.xml` file:

```xml
<gap:plugin name="phonegap-admob" source="npm"/>
```

## Ionic

```sh
ionic plugin add cordova-admob
```

*See <a href="http://ionicframework.com/" target="_blank">Ionic Framework</a> docs*

## Web
If you are using a browser platform, the plugin will be present in the window object. Note that the `deviceready` event will not be fired in browsers and the plugin will be immediately available after page has loaded.

In browser it is required to use <a href="https://support.google.com/adsense/answer/7328564" target="_blank">AdSense</a> instead of <a href="https://support.google.com/admob/answer/7356219" target="_blank">AdMob</a>. Make sure to properly configure it like the following:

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
    try {
        await admob.createBannerView(options);
    } catch (err) {
        console.log('createBannerView error', err);
    }
}
initAds();
```
</div>
<h3 class="hidden">Angular</h3>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Platform } from 'ionic-angular';
import { Admob } from '@ionic-native/admob';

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

        let options;
        if (this.platform.is('ios') || this.platform.is('android')) {
            // Running on a mobile device
            options = {
                bannerAdId: 'ca-app-pub-3940256099942544/6300978111', // AdMob Android official test
            };
        } else {
            // Running on a web browser
            options = {
                publisherId: 'ca-app-pub-XXXXXXXXXXXXXXXX', // AdSense
                adSlot: 'BBBBBBBBBB', // AdSense
            };
        }
        try {
            await this.admob.createBannerView(options);
        } catch (err) {
            console.log('createBannerView error', err);
        }
    }
}
```
</div>
</div>