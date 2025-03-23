# WME SDK Plus

WME SDK Plus is an extension to the native Waze Map Editor (WME) SDK, providing additional functionality and convenience methods for script writers. It allows you to build more powerful and feature-rich scripts for WME.

## Introduction

This library extends the WME SDK with a system of "modules," each adding a specific set of related features.  This allows script writers to selectively enable only the functionality they need.

## Installation & Initialization

To use WME SDK Plus, you first need to import the library from https://davidsl4.github.io/WMEScripts/lib/wme-sdk-plus.js.

You can do that by adding `// @require https://davidsl4.github.io/WMEScripts/lib/wme-sdk-plus.js` at the beginning of your userscript.

Then, obtain the native WME SDK instance and initialize WME SDK Plus using the `initWmeSdkPlus` function.

```javascript
async function initialize() {
  const wmeSdk = await getWmeSdk(); // Assuming getWmeSdk is your method to get the native SDK.
  const sdkPlus = await initWmeSdkPlus(wmeSdk, {
    // Optional: Enable only specific modules (see below for patch paths)
    // hooks: ['Editing.Transactions', 'DataModel.MapComments'],

    // Optional: Get a new, immutable SDK instance (default is to modify the original)
    // immutable: true
  });

  // If immutable is false (default), wmeSdk is now enhanced.
  // If immutable is true, sdkPlus is the enhanced SDK, and wmeSdk is unchanged.
  const sdk = sdkPlus || wmeSdk;

  // Now you can use the extended SDK methods:
  // sdk.Editing.doActions(...);
  // sdk.DataModel.MapComments.addMapComment(...);
  // ... etc.
}

initialize();
```