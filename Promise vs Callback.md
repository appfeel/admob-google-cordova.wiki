---
title: Promise vs Callback
description: Promise vs Callback
url: /promise-vs-callback
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---
# Promise vs Callback
All methods in this plugin return promises, both for **Capacitor** and **Cordova** versions, which are resolved when the plugin has done the asked action. However, **Cordova** also allows passing callback functions as parameters, which will be called after the plugin has done that same asked action.
<br>
<br>
The following code will have the same behaviour:

## Promise
```typescript
try {
    const data = await admob.createBannerView(options);
    console.log('Banner created succesfully returning:', data);
} catch (err) {
    console.log('Error creating banner:', err);
}
```

## Callback
```typescript
const onSuccess = (data) => {
    console.log('Banner created succesfully returning:', data);
}
const onFailure = (err) => {
    console.log('Error creating banner:', err);
}

admob.createBannerView(options, onSuccess, onFailure);
```