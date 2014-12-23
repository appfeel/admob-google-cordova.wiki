Request an interstitial ad. 
 
*Note:* If `options.autoShowInterstitial` is set to true, the ad will automatically be displayed. Otherwise you need to call `showInterstitialAd()` when `admob.events.onAdLoaded` event is raised.

If you already called `requestInterstitialAd()` but the interstitial has never been shown, the following calls to `requestInterstitialAd()` will result in the ad being inmediately available (the one that was obtained in the first call).

```javascript
requestInterstitialAd(options, success, fail);
```

* options: setup options (see [options](#options)).
* success: success callback.
* failure: failure callback.
