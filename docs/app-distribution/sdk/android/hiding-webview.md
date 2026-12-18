---
id: hiding-webview
title: Hiding WebView Elements from Video
sidebar_label: Hiding WebView Elements
description: Hide HTML elements in WebView components from session recordings made by the Sauce Mobile Beta SDK on Android.
---

<p><span className="sauceYellow">Beta release</span></p>

A page shown in a `WebView` can contain sensitive information, such as a password field or credit card details. With `hideWebViewElements`, you choose HTML elements by CSS selector, and the SDK covers them in every screenshot before the screenshot is uploaded.

To hide a whole `WebView`, for example a sign-in page, use [`hideView`](#hiding-a-whole-webview) instead.

## Requirements

- Sauce Mobile Beta SDK for Android 2.3.2 or later. In earlier versions, only the first matching element is hidden, and the session's video can end when the page changes.
- Android 6.0 (API level 23) or later. On earlier Android versions, the SDK takes no screenshots of a screen that shows a `WebView` while a selector is set.
- JavaScript is enabled in the `WebView`. The SDK reads the position of the elements with a script.

## Syntax

Call `hideWebViewElements` once, before the page is shown, with a CSS selector:

```java
TestFairy.hideWebViewElements("#password");
```

The SDK finds every `WebView` on the screen and covers each element that matches the selector with a black rectangle.

To hide several elements, pass one selector list, separated by commas:

```java
TestFairy.hideWebViewElements("#user-name, #password, .card-number");
```

A selector that matches several elements hides all of them:

```java
TestFairy.hideWebViewElements("input");
```

## What to Know

- Call `hideWebViewElements` with one selector per app process. If you set more than one selector, with two or more calls, the SDK takes no screenshots of a screen that shows a `WebView`. Use a selector list instead, as shown above.
- Do not use single quotes in the selector. For an attribute value, use double quotes: `TestFairy.hideWebViewElements("input[type=\"password\"]")`.
- The selector applies to every `WebView` in your app until the app process ends. There is no call that removes it.
- While a selector is set, a screen that shows a `WebView` is recorded only if at least one element on its page matches the selector. On a page without a match, the SDK takes no screenshots.
- While a page loads another page or closes, the SDK can skip a screenshot. The recording continues with the next one.

## Hiding a Whole WebView

To hide a complete `WebView`, pass the view to `hideView`:

```java
TestFairy.hideView(webView);
```

The SDK then leaves the view out of every screenshot. It runs no script in the page, and the rules in [What to Know](#what-to-know) do not apply. Use `hideView` for a page that should not be recorded at all, such as a sign-in page. See [Hiding Sensitive Data](/app-distribution/sdk/security/hiding-data) for the other ways to call it.
