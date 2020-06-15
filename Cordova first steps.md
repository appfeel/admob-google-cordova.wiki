---
title: Cordova-Phonegap first steps
description: First steps
url: /cordova-first-steps
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---

# First steps
When working on an android or ios device, keep in mind that the plugin will be available only after 'deviceready' event.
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
import { Admob } from '@ionic-native/admob';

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
