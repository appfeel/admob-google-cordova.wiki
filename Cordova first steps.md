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
When working on a device, keep in mind the plugin will be available after the device is ready. Always wait for this event called 'deviceready'.
The plugin can be always be found inside the window object.<br>

Keep in mind that the ids used in the example are for Android dev tests. If you do not replace them use the [isTest option](./setOptions#admoboptions).
<!--CODE-TABS:["javascript","angular"]ID:"cordovafirststeps"-->
<div class="code-sample" id="cordovafirststeps">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
document.addEventListener('deviceready', this.onDeviceReady, false);

async function onDeviceReady() {
    await admob.createBannerView({ bannerAdId: 'ca-app-pub-3940256099942544/6300978111' });
}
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

    async ngOnInit(): Promise<void> {
        await this.platform.ready();
        await this.admob.createBannerView({ bannerAdId: 'ca-app-pub-3940256099942544/6300978111' });
    }
}
```
</div>
</div>

*Angular* is referring to Angular2 version and up, for AngularJS (Angular1) see [this example](./Angular.js,%20Ionic%20apps)
