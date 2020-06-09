---
title: Show banner ad
description: Show banner ad
url: /show-banner-ad
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---
# showBannerAd()
Show banner ads. You must call [createBannerView](./createBannerView) first, otherwise it will result in failure callback and no ads will be shown.

*Note:* It is not necessary to call this method if `autoShowBanner` was set to true when calling [setOptions](./setOptions) or [createBannerView](./createBannerView) (if you didn't specified `autoShowBanner`, it is true by default).

```typescript
try {
    await admob.showBannerAd(true);
} catch (err) {
    console.log('Error showing/hiding banner:', err);
}
```

* show[boolean]: Indicates whether to show or hide the current banner ad.