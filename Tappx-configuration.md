Optionally, this plugin allows you to make requests to Tappx ads.

[Tappx](http://www.tappx.com/?h=dec334d63287772de859bdb4e977fce6) is a **FREE** ad exchange community that enables you to exchange ads between community apps. With this plugin it's possible to configure how much traffic is diverted to Tappx.

For example, to let the plugin request Tappx ads 80% of the available impression requests, specify the following options (the remaining 20% impression requests will be sent to AdMob):

```javascript
    
    function onDeviceReady() {
      document.removeEventListener('deviceready', onDeviceReady, false);
      
      // Set AdMobAds options:
      admob.setOptions({
        publisherId:          "ca-app-pub-8440343014846849/3119840614",  // Required
        interstitialAdId:     "ca-app-pub-8440343014846849/4596573817",  // Optional
        tappxIdiOs:           "/120940746/Pub-2702-iOS-8226",            // Optional
        tappxIdAndroid:       "/120940746/Pub-2700-Android-8171",        // Optional
        tappxShare:           0.8                                        // Optional
      });
      
      // Start showing banners (atomatic when autoShowBanner is set to true)
      admob.createBannerView();
      
      // Request interstitial (will present automatically when autoShowInterstitial is set to true)
      admob.requestInterstitial();
    }
    
    document.addEventListener("deviceready", onDeviceReady, false);
```

If you don't specify tappxId, no tappx ad requests will be placed (even if you specify a tappxShare).