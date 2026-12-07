---
# cordova-docs build metadata
title: Statusbar
description: Control the device status bar.
---
<!---
# license: Licensed to the Apache Software Foundation (ASF) under one
#         or more contributor license agreements.  See the NOTICE file
#         distributed with this work for additional information
#         regarding copyright ownership.  The ASF licenses this file
#         to you under the Apache License, Version 2.0 (the
#         "License"); you may not use this file except in compliance
#         with the License.  You may obtain a copy of the License at
#
#           http://www.apache.org/licenses/LICENSE-2.0
#
#         Unless required by applicable law or agreed to in writing,
#         software distributed under the License is distributed on an
#         "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
#         KIND, either express or implied.  See the License for the
#         specific language governing permissions and limitations
#         under the License.
-->

# cordova-plugin-statusbar

[![npm - Latest](https://img.shields.io/npm/v/cordova-plugin-statusbar/latest?label=Latest%20Release%20(npm))](https://npmjs.com/package/cordova-plugin-statusbar)
[![GitHub](https://img.shields.io/github/package-json/v/apache/cordova-plugin-statusbar?label=Development%20(Git))](https://github.com/apache/cordova-plugin-statusbar)

[![GitHub - Node Workflow](https://github.com/apache/cordova-plugin-statusbar/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/apache/cordova-plugin-statusbar/actions/workflows/ci.yml?query=branch%3Amaster)
[![Android Testsuite](https://github.com/apache/cordova-plugin-statusbar/actions/workflows/android.yml/badge.svg)](https://github.com/apache/cordova-plugin-statusbar/actions/workflows/android.yml)
[![Chrome Testsuite](https://github.com/apache/cordova-plugin-statusbar/actions/workflows/chrome.yml/badge.svg)](https://github.com/apache/cordova-plugin-statusbar/actions/workflows/chrome.yml)
[![iOS Testsuite](https://github.com/apache/cordova-plugin-statusbar/actions/workflows/ios.yml/badge.svg)](https://github.com/apache/cordova-plugin-statusbar/actions/workflows/ios.yml)
[![Lint Test](https://github.com/apache/cordova-plugin-statusbar/actions/workflows/lint.yml/badge.svg)](https://github.com/apache/cordova-plugin-statusbar/actions/workflows/lint.yml)
[![GitHub - Release Audit Workflow](https://github.com/apache/cordova-plugin-statusbar/actions/workflows/release-audit.yml/badge.svg?branch=master)](https://github.com/apache/cordova-plugin-statusbar/actions/workflows/release-audit.yml?query=branch%3Amaster)

> The `StatusBar` object provides some functions to customize the iOS and Android StatusBar.

> [!WARNING]
> This plugin is deprecated. Use the status bar functionality built into the Cordova platform cores instead.

## Deprecation and migration

Basic status bar support is built into [cordova-android 15.0.0](https://cordova.apache.org/announcements/2026/03/06/cordova-android-15.0.0.html) and [cordova-ios 8.0.0](https://cordova.apache.org/announcements/2025/11/23/cordova-ios-8.0.0.html) and later. The built-in JavaScript API is `window.statusbar`. Some features require newer platform versions.

### Migration

#### Migrating an app

1. Check which features your app uses in the table below and update Cordova Android and iOS to the required versions.
2. Replace the plugin's JavaScript calls and update your `config.xml` preferences or HTML meta tags. Use `window.statusbar` after `deviceready`.
3. Remove the plugin and rebuild the app.

   ```sh
   cordova plugin remove cordova-plugin-statusbar
   ```

4. Verify the status bar's appearance, visibility, and layout on each platform you support. Test with the plugin removed because the cores forward visibility and color operations to it while it is installed.

#### API and configuration replacements

| Task | Plugin (Old Way) | Built-in replacement |
| --- | --- | --- |
| Choose light or dark text and icons | **`config.xml` preference** [`StatusBarStyle`](#configxml)<br>**JavaScript API** [`StatusBar.styleDefault()`](#statusbarstyledefault), [`StatusBar.styleLightContent()`](#statusbarstylelightcontent) | **`config.xml` preference** Set `StatusBarBackgroundColor`.<br>**JavaScript API** Call `window.statusbar.setBackgroundColor(cssColor)` at runtime.<br>Use a dark color for light text and icons, or a light color for dark text and icons. See the [platform version requirements](#light-or-dark-text-and-icons). |
| Show, hide, or check visibility | **JavaScript API** [`StatusBar.show()`](#statusbarshow), [`StatusBar.hide()`](#statusbarhide), [`StatusBar.isVisible`](#statusbarisvisible) | **JavaScript API** Set or read `window.statusbar.visible`. See the [Android version limitation](#show-hide-visibility). |
| Set the background color | **`config.xml` preference** [`StatusBarBackgroundColor`](#configxml)<br>**JavaScript API** [`StatusBar.backgroundColorByName()`](#statusbarbackgroundcolorbyname), [`StatusBar.backgroundColorByHexString()`](#statusbarbackgroundcolorbyhexstring) | **`config.xml` preference** Keep `StatusBarBackgroundColor`.<br>**JavaScript API** Call `window.statusbar.setBackgroundColor(cssColor)` at runtime.<br>**HTML meta tag** iOS also supports `theme-color`.<br>See [color formats and platform behavior](#background-color). |
| Draw beneath the status bar or reserve space | **`config.xml` preference** [`StatusBarOverlaysWebView`](#configxml)<br>**JavaScript API** [`StatusBar.overlaysWebView()`](#statusbaroverlayswebview) | **`config.xml` preference** Android uses `AndroidEdgeToEdge`.<br>**HTML meta tag** iOS uses `viewport-fit` in the viewport meta tag.<br>See [layout options and limitations](#overlay-the-webview-or-reserve-space-for-the-bar). |
| Handle status bar taps or configure scroll-to-top | **`config.xml` preference** [`StatusBarDefaultScrollToTop`](#configxml) (iOS only)<br>**JavaScript event** [`statusTap`](#statustap) (iOS only) | [No direct replacement](#status-bar-tap-and-scroll-to-top-configuration). |

#### Light or dark text and icons

- **Android** chooses the icon and text appearance based on the background color. This also applies to runtime color changes in edge-to-edge mode starting in [cordova-android 15.1.0](https://cordova.apache.org/announcements/2026/07/22/cordova-android-15.1.0.html).
- **iOS** chooses the appearance automatically on iOS 18.5 and later. Starting in [cordova-ios 8.2.0](https://cordova.apache.org/announcements/2026/11/09/cordova-ios-8.2.0.html), Cordova chooses the appearance based on background luminance on earlier iOS versions.

#### Show, hide, visibility

Set `window.statusbar.visible` to `true` to show the bar or `false` to hide it. With the plugin removed, the getter returns the last value assigned in JavaScript and starts at `true`.

- **Android** changes the visibility of Cordova's background view in cordova-android 15.1.0. Showing or hiding the system status bar in both layout modes, including edge-to-edge, is available on [cordova-android `master`](https://github.com/apache/cordova-android/pull/2000). A swipe from the top can temporarily reveal a hidden system bar.
- **iOS** shows or hides the system status bar when you set the property.

#### Background color

Both cores accept CSS colors that the WebView computes as `rgb()` or `rgba()`, such as `rebeccapurple` or `#RRGGBBAA`. This includes alpha starting in cordova-android 15.1.0 and [cordova-ios 8.1.1](https://cordova.apache.org/announcements/2026/07/07/cordova-ios-8.1.1.html).

- **Android** keeps the status bar transparent in edge-to-edge mode. Your app's content provides the background. Use the color API to select the appearance of the text and icons.
- **iOS** can read the background color from `<meta name="theme-color" content="#ffffff">`. You can update the tag at runtime or call `window.statusbar.setBackgroundColor(cssColor)` for an explicit override. When drawing beneath the bar, you can style the content behind it with CSS.

If you test while the plugin is still installed, Android forwards the color as `#AARRGGBB` and iOS forwards an opaque `#RRGGBB` value. [cordova-android `master`](https://github.com/apache/cordova-android/pull/2049) rounds fractional alpha to a whole byte before forwarding.

#### Overlay the WebView or reserve space for the bar

- **Android** uses `AndroidEdgeToEdge` in `config.xml` to choose the app's layout mode. Remove `StatusBarOverlaysWebView` from the Android configuration. The core has no equivalent to the plugin's runtime `overlaysWebView()` toggle. [Viewport-based layout support](https://github.com/apache/cordova-android/pull/2010) is proposed and is unavailable in cordova-android 15.1.0.
- **iOS** uses `viewport-fit=cover` in the viewport meta tag to draw beneath the status bar. Omit it or use `viewport-fit=auto` for automatic safe-area insets. With `cover`, use CSS such as `env(safe-area-inset-top)` to keep interactive content clear of the bar. To control the system bar itself, use [`window.statusbar.visible`](#show-hide-visibility).

#### Status bar tap and scroll-to-top configuration

Apps that depend on the plugin's iOS `statusTap` event or `StatusBarDefaultScrollToTop` preference need their own implementation.

The documentation below describes the deprecated plugin API for existing users.

## Installation

This installation method requires cordova 5.0+

    cordova plugin add cordova-plugin-statusbar

It is also possible to install via repo url directly ( unstable )

    cordova plugin add https://github.com/apache/cordova-plugin-statusbar.git


Preferences
-----------

#### config.xml

-  __StatusBarOverlaysWebView__ (boolean, defaults to true). Make the statusbar overlay or not overlay the WebView at startup.

        <preference name="StatusBarOverlaysWebView" value="true" />

    ##### iOS Specifics

    The status bar will be transparent if `StatusBarOverlaysWebView` is set to `true`. A background color cannot be applied. Since iOS 11 you must also include `viewport-fit=cover` in your `<meta name="viewport" content="...">` tag if you want the status bar to overlay the webview:

    ```html
    <meta name="viewport" content="initial-scale=1, width=device-width, viewport-fit=cover">
    ```

    ##### Android Quirks
    
    Only supported on Android 5 or later. Earlier versions will ignore this preference.

- __StatusBarBackgroundColor__ (color hex string, no default value). Set the background color of the statusbar by a hex string (#RRGGBB) at startup. If this value is not set, the background color will be transparent.

        <preference name="StatusBarBackgroundColor" value="#000000" />

    #### Android Specifics

    If `StatusBarOverlaysWebView` is set to true, then a 8 digit hex (#AARRGGBB) string can optionally be used to define the transparency.

- __StatusBarStyle__ (status bar style, defaults to lightcontent). Set the status bar style (e.g. text color). Available options: `default`, `lightcontent`.

        <preference name="StatusBarStyle" value="lightcontent" />

- __StatusBarDefaultScrollToTop__ (boolean, defaults to false). On iOS, allows the Cordova WebView to use default scroll-to-top behavior. Defaults to false so you can listen to the "statusTap" event (described below) and customize the behavior instead.

        <preference name="StatusBarDefaultScrollToTop" value="false" />

### Android Quirks
The Android 5+ guidelines specify using a different color for the statusbar than your main app color (unlike the uniform statusbar color of many iOS apps), so you may want to set the statusbar color at runtime instead via `StatusBar.backgroundColorByHexString` or `StatusBar.backgroundColorByName`. One way to do that would be:
```js
if (cordova.platformId == 'android') {
    StatusBar.backgroundColorByHexString("#333");
}
```

It is also possible to make the status bar semi-transparent. Android uses hexadecimal ARGB values, which are formatted as #AARRGGBB. That first pair of letters, the AA, represent the alpha channel. You must convert your decimal opacity values to a hexadecimal value. You can read more about it [here](https://stackoverflow.com/questions/5445085/understanding-colors-on-android-six-characters/11019879#11019879).

For example, a black status bar with 20% opacity:
```js
if (cordova.platformId == 'android') {
    StatusBar.overlaysWebView(true);
    StatusBar.backgroundColorByHexString('#33000000');
}
```

Hiding at startup
-----------

During runtime you can use the StatusBar.hide function below, but if you want the StatusBar to be hidden at app startup on iOS, you must modify your app's Info.plist file.

Add/edit these two attributes if not present. Set **"Status bar is initially hidden"** to **"YES"** and set **"View controller-based status bar appearance"** to **"NO"**. If you edit it manually without Xcode, the keys and values are:


	<key>UIStatusBarHidden</key>
	<true/>
	<key>UIViewControllerBasedStatusBarAppearance</key>
	<false/>


Methods
-------
This plugin defines global `StatusBar` object.

Although in the global scope, it is not available until after the `deviceready` event.

    document.addEventListener("deviceready", onDeviceReady, false);
    function onDeviceReady() {
        console.log(StatusBar);
    }

- StatusBar.overlaysWebView
- StatusBar.styleDefault
- StatusBar.styleLightContent
- StatusBar.backgroundColorByName
- StatusBar.backgroundColorByHexString
- StatusBar.hide
- StatusBar.show

Properties
--------

- StatusBar.isVisible

Events
------

- statusTap

StatusBar.overlaysWebView
=================

Make the statusbar overlay or not overlay the WebView.

    StatusBar.overlaysWebView(true);

Description
-----------

Set to true to make the statusbar overlay on top of your app. Ensure that you adjust your styling accordingly so that your app's title bar or content is not covered. Set to false to make the statusbar solid and not overlay your app. You can then set the style and background color to suit using the other functions.


Supported Platforms
-------------------

- iOS
- Android 5+

Quick Example
-------------

    StatusBar.overlaysWebView(true);
    StatusBar.overlaysWebView(false);

StatusBar.styleDefault
=================

Use the default statusbar (dark text, for light backgrounds).

    StatusBar.styleDefault();


Supported Platforms
-------------------

- iOS
- Android 6+

StatusBar.styleLightContent
=================

Use the lightContent statusbar (light text, for dark backgrounds).

    StatusBar.styleLightContent();


Supported Platforms
-------------------

- iOS
- Android 6+

StatusBar.backgroundColorByName
=================

On iOS, when you set StatusBar.overlaysWebView to false, you can set the background color of the statusbar by color name.

    StatusBar.backgroundColorByName("red");

Supported color names are:

    black, darkGray, lightGray, white, gray, red, green, blue, cyan, yellow, magenta, orange, purple, brown


Supported Platforms
-------------------

- iOS
- Android

StatusBar.backgroundColorByHexString
=================

Sets the background color of the statusbar by a hex string.

    StatusBar.backgroundColorByHexString("#C0C0C0");

CSS shorthand properties are also supported.

    StatusBar.backgroundColorByHexString("#333"); // => #333333
    StatusBar.backgroundColorByHexString("#FAB"); // => #FFAABB

On iOS you can set the background color of the statusbar by a hex string (#RRGGBB) if StatusBar.overlaysWebView is false.

On Android, when StatusBar.overlaysWebView is true you can also specify values as #AARRGGBB, where AA is an alpha value.

Supported Platforms
-------------------

- iOS
- Android

StatusBar.hide
=================

Hide the statusbar.

    StatusBar.hide();


Supported Platforms
-------------------

- iOS
- Android

StatusBar.show
=================

Shows the statusbar.

    StatusBar.show();


Supported Platforms
-------------------

- iOS
- Android

StatusBar.isVisible
=================

Read this property to see if the statusbar is visible or not.

    if (StatusBar.isVisible) {
    	// do something
    }


Supported Platforms
-------------------

- iOS
- Android

statusTap
=========

Listen for this event to know if the statusbar was tapped.

    window.addEventListener('statusTap', function() {
        // scroll-up with document.body.scrollTop = 0; or do whatever you want
    });


Supported Platforms
-------------------

- iOS
