---
title: Create banner view
description: Create banner view
url: /create-banner-view
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---
# createBannerView()
Creates a new banner view. Call this method in order to be able to start create a banner. Returns a promise.

```typescript
try {
    await admob.createBannerView(options);
} catch (err) {
    console.log('Error creating banner:', err);
}
```

* options: setup options (see [setOptions](./setOptions)).
