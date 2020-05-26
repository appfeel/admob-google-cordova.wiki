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
    
## onAdLoaded
Called when an ad is received.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType can be `admob.AD_TYPE.BANNER` or `admob.AD_TYPE.INTERSTITIAL`

### Cordova
#### Javascript
```typescript
document.addEventListener(admob.events.onAdLoaded, event => { });
```

#### Angular
```typescript
this.admob.onAdLoaded().subscribe(event => { });
```

### Capacitor
```typescript
AdMobAds.addListener('onAdLoaded', event => { });
```

## onAdFailedToLoad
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

### Cordova
#### Javascript
```typescript
document.addEventListener(admob.events.onAdFailedToLoad, event => { });
```

#### Angular
```typescript
this.admob.onAdFailedToLoad().subscribe(event => { });
```

### Capacitor
```typescript
AdMobAds.addListener('onAdFailedToLoad', event => { });
```

## onAdOpened
Called when an ad opens an overlay that covers the screen.
Please note that `onPause` event is raised when an interstitial is shown.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType can be `admob.AD_TYPE.BANNER` or `admob.AD_TYPE.INTERSTITIAL`

### Cordova
#### Javascript
```typescript
document.addEventListener(admob.events.onAdOpened, event => { });
```

#### Angular
```typescript
this.admob.onAdOpened().subscribe(event => { });
```

### Capacitor
```typescript
AdMobAds.addListener('onAdOpened', event => { });
```

## onAdClosed
Called when the user is about to return to the application after clicking on an ad.
Please note that `onResume` event is raised when an interstitial is closed.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType can be `admob.AD_TYPE.BANNER` or `admob.AD_TYPE.INTERSTITIAL`

### Cordova
#### Javascript
```typescript
document.addEventListener(admob.events.onAdClosed, event => { });
```

#### Angular
```typescript
this.admob.onAdClosed().subscribe(event => { });
```

### Capacitor
```typescript
AdMobAds.addListener('onAdClosed', event => { });
```

## onAdLeftApplication
Called when the user has clicked an ad and lefts the current application.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType can be `admob.AD_TYPE.BANNER`, `admob.AD_TYPE.INTERSTITIAL` or `admob.AD_TYPE.AD_TYPE_REWARDED`

### Cordova
#### Javascript
```typescript
document.addEventListener(admob.events.onAdLeftApplication, event => { });
```

#### Angular
```typescript
this.admob.onAdLeftApplication().subscribe(event => { });
```

### Capacitor
```typescript
AdMobAds.addListener('onAdLeftApplication', event => { });
```

## onRewardedAd
Called when the user has earn the reward from a rewarded ad.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType is `admob.AD_TYPE.AD_TYPE_REWARDED`

### Cordova
#### Javascript
```typescript
document.addEventListener(admob.events.onRewardedAd, event => { });
```

#### Angular
```typescript
this.admob.onRewardedAd().subscribe(event => { });
```

### Capacitor
```typescript
AdMobAds.addListener('onRewardedAd', event => { });
```

## onRewardedAdVideoStarted
Called when the rewarded video ad has started.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType is `admob.AD_TYPE.AD_TYPE_REWARDED`

### Cordova
#### Javascript
```typescript
document.addEventListener(admob.events.onRewardedAdVideoStarted, event => { });
```

#### Angular
```typescript
this.admob.onRewardedAdVideoStarted().subscribe(event => { });
```

### Capacitor
```typescript
AdMobAds.addListener('onRewardedAdVideoStarted', event => { });
```

## onRewardedAdVideoCompleted
Called when the rewarded video ad has been completed.

* event: JSON object.  
*Example:* `{ adType : "banner" }`  
  * adType is `admob.AD_TYPE.AD_TYPE_REWARDED`

### Cordova
#### Javascript
```typescript
document.addEventListener(admob.events.onRewardedAdVideoCompleted, event => { });
```

#### Angular
```typescript
this.admob.onRewardedAdVideoCompleted().subscribe(event => { });
```

### Capacitor
```typescript
AdMobAds.addListener('onRewardedAdVideoCompleted', event => { });
```
