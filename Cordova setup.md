# Setup
## Requirements

Make sure you have <a href="https://cordova.apache.org/docs/en/latest/guide/cli/" target="_blank">Cordova</a> properly configured with the corresponding android or ios platform (see the <a href="https://cordova.apache.org/docs/en/latest/guide/cli/#add%2Dplatforms" target="_blank">official docs</a>).

## Cordova CLI

```sh
cordova plugin add cordova-admob
```
*See <a href="http://cordova.apache.org/docs/en/edge/guide_cli_index.md.html#The%20Command%2Dline%20Interface" target="_blank">Cordova CLI (Command-line Interface)</a> docs*

## Phonegap CLI

```sh
phonegap local plugin add cordova-admob
```

## Phonegap build
To use in <a href="https://build.phonegap.com" target="_blank">Phonegap Build</a>, place the following tag in your `config.xml` file:

```xml
<gap:plugin name="phonegap-admob" source="npm"/>
```

## Ionic

```sh
ionic plugin add cordova-admob
```
**Note:** No ads will be served on apps with package name `io.ionic.starter`. This is the default package name for new `ionic` apps. Make sure to rename the package name so ads can be displayed.

*See <a href="http://ionicframework.com/" target="_blank">Ionic Framework</a> docs*
