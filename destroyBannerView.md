---
title: Destroy banner view
description: Destroy banner view
url: /destroy-banner-view
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---
# destroyBannerView()
Hide and destroy banner view. Call this method when you want to destroy banner view. It is not necessary to call this method when the app closed, as it will be automatically called by the plugin.

```typescript
try {
    await admob.destroyBannerView();
} catch (err) {
    console.log('Error destroying banner:', err);
}
```