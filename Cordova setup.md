---
title: Cordova - Phonegap Setup
description: Cordova - Phonegap Setup
url: /cordova-setup
contributors:
  - appfeel
  - bitgenoma
  - marcpascualsanchez
  - miqmago
---

# Setup
## Requirements
Before following the setup make sure you have <a href="https://cordova.apache.org/docs/en/latest/guide/cli/" target="_blank">Capacitor</a> in your project and you have added the corresponding platform (<a href="https://cordova.apache.org/docs/en/latest/guide/cli/#add%2Dplatforms" target="_blank">check the official docs</a>).

## Install
To install this plugin with <a href="Command-line Interface" target="_blank">Cordova CLI (Command-line Interface)</a>, use one of the following command lines:

```sh
cordova plugin add cordova-admob
```

If you are using the Phonegap CLI, you should use one of the following command lines:

```sh
phonegap local plugin add cordova-admob
```

## Phonegap puild
To use in <a href="https://build.phonegap.com" target="_blank">Phonegap Build</a>, place the following tag in your `config.xml` file:

```xml
<gap:plugin name="phonegap-admob" source="npm"/>
```

## Ionic
To use with <a href="http://ionicframework.com/" target="_blank">Ionic Framework</a>, use one of the following command lines:

```sh
ionic plugin add cordova-admob
```