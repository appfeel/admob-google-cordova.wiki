---
title: Capacitor first steps
description: Capacitor first steps
url: /capacitor-first-steps
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---

To use the plugin see the implementations:
<!--CODE-TABS:["javascript","angular"]ID:"capacitorfirststeps"-->
<div class="code-sample" id="capacitorfirststeps">
    <h3 class="hidden">Javascript</h3>
    <div class="code javascript hidden">

```typescript
import { Plugins } from '@capacitor/core';
import { AdMobAds } from 'admob-capacitor';

const { AdMobAds } = Plugins;

document.addEventListener('deviceready', this.onDeviceReady, false);

async function onDeviceReady() {
    await AdMobAds.createBannerView({ bannerId: 'ca-app-pub-3940256099942544/6300978111' });
}
```
</div>
<h3 class="hidden">Angular</h3>
<div class="code angular hidden">

```typescript
import { Component } from '@angular/core';
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;

@Component({
    selector: 'app-home',
    templateUrl: 'home.page.html',
    styleUrls: ['home.page.scss'],
})
export class HomePage {
    constructor() {
        document.addEventListener('deviceready', this.onDeviceReady, false)
    }

    async onDeviceReady() {
        await AdMobAds.createBannerView( { bannerId: 'ca-app-pub-3940256099942544/6300978111' });
    }
}
```
</div>
</div>

![Integrate capacitor admob plugin](https://github.com/appfeel/admob-google-cordova/wiki/demo/integrate-admob-capacitor.gif)
"Angular" is referring to Angular2 version and up, for AngularJS (Angular1) see [this example](./Angular.js,%20Ionic%20apps)