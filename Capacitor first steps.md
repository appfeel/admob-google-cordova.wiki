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

# First steps
To use the plugin see the following implementations. Keep in mind that the ids used in the example are for Android dev tests. If you do not replace them use the [isTest option](./setOptions#admoboptions).
<!--CODE-TABS:["stencil","angular","react"]ID:"capacitorfirststeps"-->
<div class="code-sample" id="capacitorfirststeps">
<h3 class="hidden">Stencil</h3>
<div class="code stencil hidden">

```typescript
import { Component } from '@stencil/core';
import { Plugins } from '@capacitor/core';
import { AdMobAdsPlugin, IAdMobAdsOptions } from 'admob-capacitor';

@Component({
    tag: 'app-home',
    styleUrl: 'app-home.css',
    shadow: false,
})
export class HomePage {

    private adMobAdsPlugin: AdMobAdsPlugin;

    async componentWillLoad() {
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        await this.adMobAdsPlugin.createBannerView({ bannerAdId: 'ca-app-pub-3940256099942544/6300978111' });
    }
}
```
</div>
<h3 class="hidden">Angular</h3>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Plugins } from '@capacitor/core';

@Component({
    selector: 'app-home',
    templateUrl: 'home.page.html',
    styleUrls: ['home.page.scss'],
})
export class HomePage implements OnInit {

    private adMobAdsPlugin: AdMobAdsPlugin;

    async ngOnInit() {
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        await this.adMobAdsPlugin.createBannerView({ bannerAdId: 'ca-app-pub-3940256099942544/6300978111' });
    }
}
```
</div>
<h3 class="hidden">React</h3>
<div class="code react hidden">

```typescript
import React, { Component } from 'react';
import { AdMobAdsPlugin } from 'admob-capacitor';
import { Plugins } from '@capacitor/core';

export default class HomePage extends Component {
    private adMobAdsPlugin: AdMobAdsPlugin;

    constructor(props: any) {
        super(props);
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
    }

    async componentDidMount() {
        await this.adMobAdsPlugin.createBannerView({ bannerAdId: 'ca-app-pub-3940256099942544/6300978111' });
    }

    render() {
        return 'your page content';
    }
}
```
</div>
</div>

![Integrate capacitor admob plugin](https://github.com/appfeel/admob-google-cordova/wiki/demo/integrate-admob-capacitor.gif)
"Angular" is referring to Angular2 version and up, for AngularJS (Angular1) see [this example](./Angular.js,%20Ionic%20apps)