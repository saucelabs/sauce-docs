---
id: release-notes
title: Android SDK Release Notes
sidebar_label: Release Notes
description: Changes in each release of the Sauce Mobile Beta SDK for Android, and the SHA-256 checksum of each artifact.
---

<p><span className="sauceYellow">Beta release</span></p>

Find out what changed in each release of the Sauce Mobile Beta SDK for Android, `com.saucelabs.mobilebeta:sauce-mobile-beta-android`. To install or upgrade the SDK, see [Integrating the Android SDK](/app-distribution/sdk/android/integrating-android).

The current release is `2.3.2`.

## 2.3.2 (2026-12-09)

Fixes for session starts, uploads, the return from the background, the feedback form, and screenshots of a WebView with hidden elements. Failed requests are now logged as warnings with their reason. The API is unchanged.

### Fixes

**Session starts and callbacks**

- `onSessionFailed` is called for every start request that `stop()` does not cancel and that starts no session: no answer, an HTTP error status, an invalid app token, or an answer the SDK cannot read. Before, no callback came.
- `stop()` cancels a start request that is still waiting for its answer, and a `begin...` call after it sends its own request at once. Before, that call was dropped.
- An exception while a start request is prepared no longer blocks every later `begin...` call of the process.
- After a start that got no answer or an HTTP error status, the next session of the same process uploads its events and attached files again. Before, both stayed offline until the app restarted.
- A request sent from an SDK callback that runs on an SDK network thread gets its answer.
- An exception thrown by `onSessionStarted`, `onSessionFailed`, `onSessionStopped` or `onSessionLengthReached` is logged and no longer stops the other listeners.

**Connections and uploads**

- The SDK's requests work in apps that route `URL.openConnection()` through their own HTTP client for the whole process, for example with `URL.setURLStreamHandlerFactory` and OkHttp. Before, the session stopped receiving data, feedback failed and no session started from the moment that client was in place, without a line in the log.
- A TLS handshake that gets no answer ends after the request's timeout. Before, one stalled handshake could stop the session's uploads for the rest of the app's run, or keep a session start waiting forever.
- A session older than the server's background limit (5 minutes unless the server sets another) records fully again after a short trip of the app to the background.
- After a session stops, a last upload of its events that fails no longer throws inside the SDK, and those events are kept on the device. Before, they were lost.

**Feedback form**

- A feedback that could not be delivered is sent again at most 3 times, one minute apart, and with its screenshot. It stays on the device and is sent again when a later session starts. Before, it was sent again every minute for as long as the app ran, with an empty screenshot.

**`hideWebViewElements`**

- A session keeps taking screenshots after a WebView with hidden elements loads another page, closes, or is covered. Before, the session's video ended there, for example at a sign-in page in a WebView.
- Every element that matches the selector is hidden in screenshots. Before, only the first match was hidden.
- The page's JavaScript timers no longer stand still when a screenshot of the page is skipped.

### Logging

- Failures are logged as warnings with the server endpoint and the reason (an HTTP status or a connection error), so they also show in apps whose release builds remove debug and verbose log calls: a failed or refused session start, failed event uploads (at most one warning every five minutes), a feedback from the form, and a user ID that could not be sent. See [Troubleshooting](/app-distribution/sdk/android/integrating-android/#troubleshooting).
- A warning when a session start goes to the SDK's built-in default server, which is no longer in service, and when `setServerEndpoint` is called with another endpoint after `begin...`.
- One info line when the SDK's requests do not go through the platform's HTTP client.
- Session and app tokens are masked in server text that the SDK logs.

### Behavior Changes

- `onSessionFailed` comes in more cases than before. A listener that calls `begin...` from it retries at once, and while the device is offline or the token is invalid, that repeats without a pause. Add a delay or a retry limit there.
- When a session reaches its length limit while the app is in the foreground, `onSessionStopped` comes before `onSessionLengthReached`, and `getSessionUrl()` returns null inside it. A `begin...` call from `onSessionLengthReached` starts a new session.

## 2.3.1 (2026-11-20)

Packaging fix for 2.3.0. The API and the behavior are unchanged.

### Fixes

- Every class of the SDK stays inside the SDK's own packages. Before, some internal classes were in single-letter packages such as `a.a`, and an app that also contained another obfuscated library with the same class names failed Gradle's duplicate-class check with `Duplicate class a.a found in modules`.

## 2.3.0 (2026-10-27)

First general availability release of the Sauce Mobile Beta SDK, the successor to the TestFairy Android SDK 1.x.

- The SDK records sessions, feedback and logs for Sauce Labs Mobile App Distribution. It installs no crash handler: [Backtrace (Sauce Labs Error Reporting)](/error-reporting/platform-integrations/android/setup/) reports crashes, and the two SDKs run in the same app.
- The package `com.testfairy` and the class names stay the same, so existing code keeps compiling. To move from the TestFairy SDK 1.x, see [Migrating an Android App from the TestFairy SDK](/app-distribution/sdk/migration/android).
- The server endpoint is required: pass it to `setServerEndpoint` before `beginWithoutCrashHandler`. The SDK's built-in default server is no longer in service.
- At every session start, the SDK generates a `sauce.correlation_id` and writes it to a linked Backtrace client, so that a crash report points to its session. See [Using Sauce Mobile Beta with Backtrace](/app-distribution/sdk/backtrace-coexistence/).

Use 2.3.2 instead of 2.3.0: the problems fixed in 2.3.1 and 2.3.2 are present in this version.

## Verifying a Download

Both Maven repositories, `maven.saucelabs.com` and `maven.testfairy.com`, publish a `.sha1` and an `.md5` file next to each artifact. The SHA-256 checksums of the AAR files are:

| Version | SHA-256 of `sauce-mobile-beta-android-<version>.aar`               |
| :------ | :----------------------------------------------------------------- |
| 2.3.2   | `b98cc0ccc696fff629b1539859aa8252640f121003006cbbfc9dc0ba14f41698` |
| 2.3.1   | `4ded07670ea59daf37c16a1a8d53c904c978220e9d1c8aaf2d1092b0f95c05ad` |
| 2.3.0   | `f455283c3340757664959289929012b7507bdb84a625319f428704e6b70569b5` |

To check a downloaded file:

```bash
shasum -a 256 sauce-mobile-beta-android-2.3.2.aar
```
