# First steps

## Android & iOS mobile apps

To use the plugin see the following implementations. Keep in mind that the ids used in the example are for Android dev tests. If you do not replace them, use the [isTest option](./setOptions#admoboptions).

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
*Angular* is referring to Angular2 version and up, for AngularJS (Angular1) see [this example](./Angular.js,%20Ionic%20apps).


## Web browser
If you are willing to use this plugin in browser using Capacitor, make sure to register the plugin as a web plugin using `registerWebPlugin()`.
Note that the `deviceready` event will not be fired in browsers and the plugin will be immediately available after page has loaded.

In browser <a href="https://support.google.com/adsense/answer/7328564" target="_blank">AdSense</a> will be used instead of <a href="https://support.google.com/admob/answer/7356219" target="_blank">AdMob</a>. Make sure to properly configure it:

<!--CODE-TABS:["stencil","angular","react"]ID:"capacitorsetup"-->
<div class="code-sample" id="capacitorsetup">
<h3 class="hidden">Stencil</h3>
<div class="code stencil hidden">

```typescript
import { Plugins, registerWebPlugin } from '@capacitor/core';
import { Component } from '@stencil/core';
import { AdMobAds, AdMobAdsPlugin, IAdMobAdsOptions, IAdMobAdsWebOptions } from 'admob-capacitor';

@Component({
    tag: 'app-home',
    styleUrl: 'app-home.css',
    shadow: false,
})
export class HomePage {

    async componentWillLoad() {
        registerWebPlugin(AdMobAds);
        const adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        let options: IAdMobAdsOptions | IAdMobAdsWebOptions = {
            publisherId: 'ca-app-pub-XXXXXXXXXXXXXXXX', // AdSense
            adSlot: 'BBBBBBBBBB', // AdSense
        };
        await adMobAdsPlugin.createBannerView(options);
    }

    render() {
        return 'Awesome monetized content';
    }
}
```
</div>
<h3 class="hidden">Angular</h3>
<div class="code angular hidden">

```typescript
import { Component, OnInit } from '@angular/core';
import { Plugins, registerWebPlugin } from '@capacitor/core';
import { AdMobAds, AdMobAdsPlugin, IAdMobAdsOptions, IAdMobAdsWebOptions } from 'admob-capacitor';

@Component({
    selector: 'app-home',
    templateUrl: 'home.html',
})
export class HomePage implements OnInit {

    constructor() { }

    async ngOnInit() {
        registerWebPlugin(AdMobAds);
        const adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        let options: IAdMobAdsOptions | IAdMobAdsWebOptions = {
            publisherId: 'ca-app-pub-XXXXXXXXXXXXXXXX', // AdSense
            adSlot: 'BBBBBBBBBB', // AdSense
        };
        await adMobAdsPlugin.createBannerView(options);
    }
}
```
</div>
<h3 class="hidden">React</h3>
<div class="code react hidden">

```typescript
import React, { Component } from 'react';
import { Plugins, registerWebPlugin } from '@capacitor/core';
import { AdMobAdsPlugin, AdMobAds, IAdMobAdsOptions, IAdMobAdsWebOptions } from 'admob-capacitor';

export default class HomePage extends Component {

    async componentDidMount() {
        registerWebPlugin(AdMobAds);
        const adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        let options: IAdMobAdsOptions | IAdMobAdsWebOptions = {
            publisherId: 'ca-app-pub-XXXXXXXXXXXXXXXX', // AdSense
            adSlot: 'BBBBBBBBBB', // AdSense
        };
        await adMobAdsPlugin.createBannerView(options);
    }

    render() {
        return 'Awesome monetized content';
    }
}
```
</div>