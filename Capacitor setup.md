---
title: Capacitor Setup
description: Capacitor Setup
url: /capacitor-setup
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---

# Setup
## Requirements
Before following the setup make sure you have [Capacitor](https://capacitor.ionicframework.com/) in your project and you have added the corresponding platform (check the [official docs](https://capacitor.ionicframework.com/docs/getting%2Dstarted)).

## Install
To install the plugin with Capacitor follow the next command lines:
```sh
npm install admob-capacitor
```

*Note that depending on how you installed capacitor, you will access it by using one of the following commands:
```sh
npx cap sync
ionic cap sync
```

## Android
### Register to Capacitor
Register plugin to your capacitor APP by editing your MainAcitivity.java (at path yourProject/android/app/src/main/java) to look like the following ([see official docs](https://capacitor.ionicframework.com/docs/plugins/android#export%2Dto%2Dcapacitor)):
```java
package io.ionic.starter; // Mantain your own package here

import android.os.Bundle;
import com.getcapacitor.BridgeActivity;
import com.getcapacitor.Plugin;
import java.util.ArrayList;
import com.appfeel.ionic.plugin.capacitor.admob.AdMobAds;

public class MainActivity extends BridgeActivity {
  @Override
  public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

// Initializes the Bridge
    this.init(savedInstanceState, new ArrayList<Class<? extends Plugin>>() {{
      add(AdMobAds.class); // Add AdMobAds as a Capacitor Plugin
    }});
  }
}
```

### Google AdMob configuration
Add your application id from AdMob in your AndroidManifest.xml (at path yourApp/android/app/src) inside the manifest tag ([see official docs](https://developers.google.com/admob/android/quick%2Dstart#update_your_androidmanifestxml)):
```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-3940256099942544~3347511713"/>
```

If you don't have any admob account and want to test it use the official android demo application ID: "ca-app-pub-3940256099942544~3347511713" used in the sample code.

Therefore AndroidManifest.xml should look more or less like this:
```xml
<?xml version="1.0" encoding="utf-8"?>
<application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">

    <meta-data
        android:name="com.google.android.gms.ads.APPLICATION_ID"
        android:value="ca-app-pub-3940256099942544~3347511713"/>

    <activity
        android:name=".MainActivity"
        android:label="@string/app_name" >
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
</application>
```

## IOS
### Update your Info.plist
In your app's Info.plist file, add a GADApplicationIdentifier key with a string value of your AdMob app ID (identified in the AdMob UI)
([see the official docs](https://developers.google.com/admob/ios/quick%2Dstart)):
```xml
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-3940256099942544~1458002511</string>
```

## Web
If you are willing to use this plugin in browser using Capacitor, make sure you register the plugin as a web plugin using '**registerWebPlugin()**'.
Note that working on web, the '**deviceready**' event will not fire, therefore the functionality can be used from the beginning.

<!--CODE-TABS:["stencil","angular","react"]ID:"capacitorfirststeps"-->
<div class="code-sample" id="capacitorfirststeps">
<h3 class="hidden">Stencil</h3>
<div class="code stencil hidden">

```typescript
import { Component, State } from '@stencil/core';
import { Plugins } from '@capacitor/core';
import { AdMobAds, AdMobAdsPlugin, IAdMobAdsOptions } from 'admob-capacitor';

@Component({
    tag: 'app-home',
    styleUrl: 'app-home.css',
    shadow: false,
})
export class HomePage {

    @State() isDevice: boolean = true;

    private adMobAdsPlugin: AdMobAdsPlugin;
    private options: IAdMobAdsOptions;

    setIsDevice() {
        if (!(/(android)/i.test(navigator.userAgent)) && !(/iPad|iPhone|iPod/i.test(navigator.userAgent))) {
            this.isDevice = false;
        }
    }

    async componentWillLoad() {
        this.setIsDevice();
        if (!this.isDevice) {
            Plugins.AdMobAds = AdMobAds;
        }
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
        this.options = {
            bannerAdId: 'ca-app-pub-3940256099942544/6300978111', // Android official test
        };
        try {
            await this.adMobAdsPlugin.createBannerView(this.options);
        } catch (err) {
            console.log('createBannerView error', err);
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
import { AdMobAds } from 'admob-capacitor';

@Component({
    selector: 'app-home',
    templateUrl: 'home.page.html',
})
export class HomePage implements OnInit {

    private adMobAdsPlugin: AdMobAdsPlugin | any;

    constructor(private platform: Platform) { }

    async ngOnInit() {
        if (this.platform.is('ios') || this.platform.is('android')) {
            // Running on a mobile device
            this.adMobAdsPlugin = Plugins.AdMobAds;
            await this.platform.ready();
        } else {
            // Running on a web browser
            registerWebPlugin(AdMobAds);
            this.adMobAdsPlugin = Plugins.AdMobAds;
        }
        await this.showBanner();
    }

    async showBanner() {
        const options = {
            bannerAdId: 'ca-app-pub-3940256099942544/6300978111', // Android official test
        };
        await this.adMobAdsPlugin.createBannerView(options);
    }
}
```
</div>
<h3 class="hidden">React</h3>
<div class="code react hidden">

```typescript
import React, { Component } from 'react';
import { AdMobAdsPlugin, AdMobAds, IAdMobAdsOptions } from 'admob-capacitor';
import { Plugins } from '@capacitor/core';

export default class HomePage extends Component {
    private adMobAdsPlugin: AdMobAdsPlugin;
    private options: IAdMobAdsOptions;

    constructor(props: any) {
        super(props);
        this.options = {
            bannerAdId: 'ca-app-pub-3940256099942544/6300978111', // Android official test
        };
        this.adMobAdsPlugin = Plugins.AdMobAds as AdMobAdsPlugin;
    }

    getIsDevice() {
        return /(android)/i.test(navigator.userAgent) || /iPad|iPhone|iPod/i.test(navigator.userAgent);
    }

    async componentDidMount() {
        if (!this.getIsDevice()) {
            this.adMobAdsPlugin = AdMobAds;
        }
        
        try {
            await this.adMobAdsPlugin.createBannerView(this.options);
        } catch (err) {
            console.log('createBannerView error', err);
        }
    }

    render() {
        return 'your page content';
    }
}
```
</div>