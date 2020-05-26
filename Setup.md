---
title: Setup
description: Setup
url: /setup
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---
## Cordova - Phonegap ##

To install this plugin with [Cordova CLI (Command-line Interface)](http://cordova.apache.org/docs/en/edge/guide_cli_index.md.html#The%20Command%2Dline%20Interface), use one of the following command lines:

```sh
cordova plugin add cordova-admob
cordova plugin add https://github.com/appfeel/admob-google-cordova.git
```

If you are using the Phonegap CLI, you should use one of the following command lines:

```sh
phonegap local plugin add cordova-admob
phonegap local plugin add https://github.com/appfeel/admob-google-cordova.git
```

To use in [Phonegap Build](https://build.phonegap.com), place the following tag in your `config.xml` file:

```xml
<gap:plugin name="phonegap-admob" source="npm"/>
```

To use with [Ionic Framework](http://ionicframework.com/), use one of the following command lines:

```sh
ionic plugin add cordova-admob
ionic plugin add https://github.com/appfeel/admob-google-cordova.git
```

## Capacitor ##

To install this plugin with Capacitor follow the command lines:
```sh
npm install admob-capacitor
ionic cap sync
```