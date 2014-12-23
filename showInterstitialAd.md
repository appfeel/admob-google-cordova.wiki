Show an interstitial ad.  

If this method is called before [requestInterstitialAd](https://github.com/appfeel/admob-google-cordova/wiki/requestInterstitialAd), failure callback will be called.
This method must be called when `admob.events.onAdLoaded` event is raised. If there is no ad available it calls fail callback.

```javascript
admob.showInterstitialAd(success, fail);
```

* success: success callback.
* failure: failure callback.