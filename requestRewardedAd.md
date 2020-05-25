---
title: Request rewarded ad
description: Request rewarded ad
url: /request-rewarded-ad
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---
Request a rewarded ad. 
 
*Note:* If `options.autoRewarded` is set to true (default), the ad will automatically be displayed. Otherwise you need to call `showRewardedAd()` when `admob.events.onAdLoaded` event is raised.

If you already called `admob.requestRewardedAd()` but the rewarded ad has never been shown, the following calls to `admob.requestRewardedAd()` will result in the ad being inmediately available (the one that was obtained in the first call).

```typescript
admob.requestRewardedAd(options, success, fail);
```

* options: setup options (see [options](./setOptions#admoboptions)).
* success: success callback.
* failure: failure callback.