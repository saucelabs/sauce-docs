---
id: setup
title: Setting Up Backtrace for macOS
sidebar_label: Setup
description: Add Backtrace to your Swift and Objective-C Cocoa projects for macOS.
---

Add Backtrace to your macOS project to automatically detect and report handled and unhandled exceptions, errors, and crashes that occur in your apps written in Swift or Objective-C.

The Backtrace Cocoa SDK supports iOS, macOS, and tvOS. This guide covers macOS-specific setup. If you're looking for iOS setup, see [Setting Up Backtrace for iOS](/error-reporting/platform-integrations/ios/setup).

After you've completed the steps on this page, the Backtrace client will be installed and setup with the default configuration settings. Crash and error reports will include the following metadata:

- system
- machine
- signal
- exception
- thread
- process

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import useBaseUrl from '@docusaurus/useBaseUrl';

## Supported Platforms

- macOS 12+

## What You'll Need

- A Backtrace account ([log in](https://backtrace.io/login) or sign up for a [free trial license](https://backtrace.io/sign-up)).
- Your subdomain name (used to connect to your Backtrace instance). For example, `https://example-subdomain.sp.backtrace.io`.
- A Backtrace project and a [submission token](/error-reporting/project-setup/submission-url).

### System Requirements

- An Xcode version that supports your target SDK. The Swift package declares Swift tools version 5.5.

## Install the SDK

Install Backtrace with Swift Package Manager in Xcode or in your package's `Package.swift` file. The `backtrace-cocoa` package supports both macOS and iOS.

:::note
**The `Backtrace` pod is deprecated.** [CocoaPods trunk is read-only](https://blog.cocoapods.org/Future-of-Xcodeproj/). Existing releases stay available on trunk. New releases omit the podspec, so projects that load it from Git or a local path must migrate before upgrading.

Remove `Backtrace` from your `Podfile` and run `pod install` in that directory. Then add Backtrace to each affected target using one of the methods below.
:::

<Tabs>
<TabItem value="xcode" label="Xcode" default>

1. In Xcode, choose **File > Add Package Dependency**.
2. Enter `https://github.com/backtrace-labs/backtrace-cocoa.git` and select a version.
3. Add the `Backtrace` library product to your app target.

</TabItem>
<TabItem value="SPM" label="Package.swift">

Add the package to the top-level `dependencies` array in `Package.swift`.

```swift
.package(url: "https://github.com/backtrace-labs/backtrace-cocoa.git", from: "2.2.1")
```

Add the `Backtrace` product to your target's `dependencies` array.

```swift
.product(name: "Backtrace", package: "backtrace-cocoa")
```

</TabItem>
</Tabs>

## Initialize the Backtrace Client

To initialize `BacktraceClient`, create `BacktraceCredentials` with your submission URL, then pass the credentials to `BacktraceClientConfiguration` and construct the client.

On macOS, you initialize the Backtrace client in `applicationDidFinishLaunching(_:)` (an `NSApplicationDelegate` method) instead of the iOS `application(_:didFinishLaunchingWithOptions:)`:

<Tabs groupId="languages">
<TabItem value="swift" label="Swift">

```swift
import Cocoa
import Backtrace

@main
class AppDelegate: NSObject, NSApplicationDelegate {

    func applicationDidFinishLaunching(_ aNotification: Notification) {
        let backtraceCredentials = BacktraceCredentials(
            submissionUrl: URL(string: "https://submit.backtrace.io/{subdomain-name}/{submission-token}/plcrash")!)
        let backtraceConfiguration = BacktraceClientConfiguration(credentials: backtraceCredentials)
        BacktraceClient.shared = try? BacktraceClient(configuration: backtraceConfiguration)
    }
}
```

</TabItem>
<TabItem value="objc" label="Objective-C">

```objc
#import "AppDelegate.h"
@import Backtrace;

@interface AppDelegate () <BacktraceClientDelegate>
@end

@implementation AppDelegate

- (void)applicationDidFinishLaunching:(NSNotification *)aNotification {
    BacktraceCredentials *credentials = [[BacktraceCredentials alloc]
                                         initWithSubmissionUrl: [NSURL URLWithString: @"https://submit.backtrace.io/{subdomain-name}/{submission-token}/plcrash"]];
    BacktraceClientConfiguration *configuration = [[BacktraceClientConfiguration alloc]
                                                   initWithCredentials: credentials];
    BacktraceClient.shared = [[BacktraceClient alloc] initWithConfiguration: configuration error: nil];
}

@end
```

</TabItem>
</Tabs>

## Catch Uncaught macOS Exceptions {#catch-uncaught-exceptions}

By default, the macOS runtime does not forward all uncaught exceptions to crash reporters. To ensure that Backtrace captures these additional exceptions, you have two options:

### Option 1: Set `NSPrincipalClass` (Recommended)

If you're migrating from CocoaPods, check that your Swift package version includes `BacktraceCrashExceptionApplication` before setting this key. The 2.2.1 Swift package omits this class. For that version, use the prebuilt [XCFrameworks](https://github.com/backtrace-labs/backtrace-cocoa/releases) or follow option 2.

Set `NSPrincipalClass` in your app's `Info.plist` to `Backtrace.BacktraceCrashExceptionApplication`. This replaces the default `NSApplication` with a Backtrace subclass that automatically intercepts and reports uncaught exceptions.

```xml
<key>NSPrincipalClass</key>
<string>Backtrace.BacktraceCrashExceptionApplication</string>
```

:::info
`BacktraceCrashExceptionApplication` is an `NSApplication` subclass that overrides `reportException(_:)` to automatically send uncaught exceptions to your Backtrace instance. This is macOS-only and has no iOS equivalent.
:::

### Option 2: Enable `NSApplicationCrashOnExceptions`

If you cannot change `NSPrincipalClass` (for example, if you already use a custom `NSApplication` subclass), you can instead opt into crashing on exceptions so that PLCrashReporter captures them:

<Tabs groupId="languages">
<TabItem value="swift" label="Swift">

```swift
UserDefaults.standard.register(defaults: ["NSApplicationCrashOnExceptions": true])
```

</TabItem>
<TabItem value="objc" label="Objective-C">

```objc
[[NSUserDefaults standardUserDefaults] registerDefaults:@{ @"NSApplicationCrashOnExceptions": @YES }];
```

</TabItem>
</Tabs>

:::caution
When using `NSApplicationCrashOnExceptions`, your app will terminate on uncaught exceptions. Make sure to use `@try ... @catch` blocks for any exceptions you want to handle gracefully.
:::

## Upload Debug Symbols

After compiling your application with the backtrace-cocoa library, make sure symbol files are generated in dSYM format and are uploaded to Backtrace to symbolicate incoming crashes.

For information on how to upload debug symbols, see [Upload Symbols to Your Project](/error-reporting/symbols/upload-symbols-to-project/).

### Set Debug Symbol Format

When building your macOS app in Xcode, make sure to configure the build settings to generate dSYM files for any build that you want to debug with Backtrace. By default, Xcode may only generate DWARF files.

To generate debug symbols in dSYM format:

1. In Xcode, go to your project target's **Build Settings**.
1. Under **Build Options**, set **Debug Information Format** to **DWARF with dSYM File**.

### Find Debug Symbols

To find dSYM files while building the project:

1. In Xcode, build your project.
1. From the **Products** folder, select your macOS app.
1. Right-click, then click **Show in Finder**.
1. Zip all the dSYM files and upload to Backtrace.

To find dSYM files while archiving the project:

1. In Xcode, archive your project.
1. To open the Archives organizer, go to **Window > Organizer** and click **Archives**.
1. Select your macOS app, then click **Show in Finder**. dSYMs are stored in a `.xcarchive` file.
1. Right-click, then click **Show Package Contents**.
1. Search for the **dSYMs** folder.
1. Zip all the dSYM files and upload to Backtrace.

## Verify the Setup

At this point, you've installed and setup the Backtrace client to automatically capture exceptions, errors, and crashes in your macOS app.

To test the integration, throw an error or exception to send a report to your Backtrace instance.

### Send an Error/NSError

<Tabs groupId="languages">
<TabItem value="swift" label="Swift">

```swift
@objc func send(error: Error,
                attachmentPaths: [String] = [],
                completion: @escaping ((BacktraceResult) -> Void))
```

</TabItem>
<TabItem value="objc" label="Objective-C">

```objc
- (void)sendWithError:(NSError * _Nonnull)error
     attachmentPaths:(NSArray<NSString *> * _Nonnull)attachmentPaths
          completion:(void (^ _Nonnull)(BacktraceResult * _Nonnull))completion;
```

</TabItem>
</Tabs>

### Send an NSException

<Tabs groupId="languages">
<TabItem value="swift" label="Swift">

```swift
@objc func send(exception: NSException?,
                attachmentPaths: [String] = [],
                completion: @escaping ((BacktraceResult) -> Void))
```

</TabItem>
<TabItem value="objc" label="Objective-C">

```objc
- (void)sendWithException:(NSException * _Nullable)exception
         attachmentPaths:(NSArray<NSString *> * _Nonnull)attachmentPaths
              completion:(void (^ _Nonnull)(BacktraceResult * _Nonnull))completion;
```

</TabItem>
</Tabs>

### Verify Native Crash Delivery

For native-crash validation, test a dedicated build outside the debugger and relaunch it with Backtrace initialized. Allow time for asynchronous submission, then verify receipt and symbolication in your Backtrace project. A handled-error test alone does not exercise capture and delivery after a fatal crash. See [Cocoa Report Delivery](/error-reporting/platform-integrations/cocoa/report-delivery/) and [macOS Troubleshooting](/error-reporting/platform-integrations/macos/troubleshooting/) for startup logging, retry behavior, and packaging checks.

## Differences from iOS

The following table summarizes the key differences between the macOS and iOS setup:

| Feature | macOS | iOS |
| --- | --- | --- |
| **Minimum OS version** | macOS 12+ | iOS 13+ |
| **App delegate method** | `applicationDidFinishLaunching(_:)` | `application(_:didFinishLaunchingWithOptions:)` |
| **App delegate protocol** | `NSApplicationDelegate` | `UIApplicationDelegate` |
| **Uncaught exception handling** | `BacktraceCrashExceptionApplication` via `NSPrincipalClass` | Not needed (UIKit forwards exceptions) |
| **Framework import** | `Cocoa` / `AppKit` | `UIKit` |
