---
title: First steps
description: First steps
url: /first-steps
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---

# Cordova #
In case you are using plain javascript, the plugin can be found inside the window object:
```typescript
document.addEventListener('deviceready', this.onDeviceReady, false);

async function onDeviceReady() {
    await admob.createBannerView({ publisherId: 'ca-app-pub-3940256099942544~3347511713' });
}
```

### Angular ###
While using Cordova and Angular you can alternatively get the plugin through the class constructor:
```typescript
constructor(private admob: Admob) { }
```

And then create a banner waiting for the 'deviceready' event:
```typescript
constructor(private admob: Admob) {
  document.addEventListener('deviceready', this.onDeviceReady, false);
}

async function onDeviceReady() {
    await admob.createBannerView({ publisherId: 'ca-app-pub-3940256099942544~3347511713' });
}
```

# Capacitor #
To import the plugins object and extract the AdMobAds plugin do the following:
```typescript
import { Plugins } from '@capacitor/core';

const { AdMobAds } = Plugins;
```

After importing the plugin it is ready to be used:
```typescript
document.addEventListener('deviceready', this.onDeviceReady, false);

async function onDeviceReady() {
    await AdMobAds.createBannerView({ publisherId: 'ca-app-pub-3940256099942544~3347511713' });
}
```

### Angular ###
When using Capacitor and Angular the complete setup looks like the following:
![Integrate capacitor admob plugin](https://github.com/appfeel/admob-google-cordova/wiki/demo/integrate-admob-capacitor.gif)