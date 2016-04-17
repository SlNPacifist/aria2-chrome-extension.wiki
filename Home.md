# Aria2 Google Chrome extension

This project aims to be a better way to manage your Aria2 instance. [Aria2](https://aria2.github.io/) is a lightweight multi-protocol & multi-source command-line download utility, which can be run as a daemon. This extensions uses Aria2 [RPC](https://aria2.github.io/manual/en/html/aria2c.html#rpc-interface).

## Project structure

Since this is a Google Chrome extension, it contains html pages, scripts and other resources (like css files, images, fonts). Main folder for all of the source is `src` directory. This folder can be targeted as an "unpacked extension" in Google Chrome.

Google documentations for developing extensions can be found [here](https://developer.chrome.com/extensions/getstarted).

Every page in this extension is an [angular.js v1](https://angularjs.org/) application. Standalone scripts, however, do not use any parts of angular.

Parts of extension:

* `webui-aria2` folder contains submodule, which is a fork of [hottest interface to interact with aria2](https://github.com/ziahamza/webui-aria2). Fork in this folder is created especially to be compatible with extension.
* `libs` folder contains external libraries used in this extension.
* `common` folder contains internal libraries used in different parts of extension.
* `services` folder contains libraries from `common` folder as angular.js services.
* `context_menu` folder contains files used to add [context menu items](https://developer.chrome.com/extensions/contextMenus).
* `options` folder contains page for managing project [options](https://developer.chrome.com/extensions/optionsV2).
* `popup` folder contains [browser action](https://developer.chrome.com/extensions/browserAction) page.
* `manifest.json` [describes](https://developer.chrome.com/extensions/manifest) extension.