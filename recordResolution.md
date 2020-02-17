---
title: Record resolution
description: Record resolution
url: /record-resolution
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---
Records the purchase status and conversion events.

```javascript
admob.recordResolution(purchaseId, resolution, success, fail);
```

* purchaseId: The id of the purchase (you will get it when `admob.events.onInAppPurchase` event is called).
* resolution: The result of a purchase. The value can be:
  * admob.PURCHASE_RESOLUTION.RESOLUTION_CANCELED: A resolution indicating the purchase was canceled.
  * admob.PURCHASE_RESOLUTION.RESOLUTION_FAILURE: A resolution indicating the purchase failed.
  * admob.PURCHASE_RESOLUTION.RESOLUTION_INVALID_PRODUCT: A resolution indicating the product is invalid.
  * admob.PURCHASE_RESOLUTION.RESOLUTION_SUCCESS: A resolution indicating the purchase was successful.
* success: success callback.
* failure: failure callback.