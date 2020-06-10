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
Before following the setup make sure you have (Capacitor)[https://cordova.apache.org/docs/en/latest/guide/cli/] in your project and you have added the corresponding platform (check the (official docs)[https://cordova.apache.org/docs/en/latest/guide/cli/#add%2Dplatforms]).

## Install
To install this plugin with [Cordova CLI (Command-line Interface)](http://cordova.apache.org/docs/en/edge/guide_cli_index.md.html#The%20Command%2Dline%20Interface), use one of the following command lines:

```sh
cordova plugin add cordova-admob
```

If you are using the Phonegap CLI, you should use one of the following command lines:

```sh
phonegap local plugin add cordova-admob
```

## Phonegap puild
To use in [Phonegap Build](https://build.phonegap.com), place the following tag in your `config.xml` file:

```xml
<gap:plugin name="phonegap-admob" source="npm"/>
```

## Ionic
To use with [Ionic Framework](http://ionicframework.com/), use one of the following command lines:

```sh
ionic plugin add cordova-admob
```