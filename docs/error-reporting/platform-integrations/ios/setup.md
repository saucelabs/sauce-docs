---
id: setup
title: Setting Up Backtrace for iOS
sidebar_label: Setup
description: Add Backtrace to your Swift and Objective-C Cocoa projects for iOS.
---

Add Backtrace to your iOS project to automatically detect and report handled and unhandled exceptions, errors, and crashes that occur in your apps written in Swift or Objective-C.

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

- iOS 13+
- macOS 12+
- tvOS 13+

### Privacy manifest

The iOS SDK contains a privacy manifest to declare the types of data accessed on the device. Refer to this [source document](https://github.com/backtrace-labs/backtrace-cocoa/blob/master/Sources/Resources/PrivacyInfo.xcprivacy) for the specific types of data collected by the SDK.

## What You'll Need

- A Backtrace account ([log in](https://backtrace.io/login) or sign up for a [free trial license](https://backtrace.io/sign-up)).
- Your subdomain name (used to connect to your Backtrace instance). For example, `https://example-subdomain.sp.backtrace.io`.
- A Backtrace project and a [submission token](/error-reporting/project-setup/submission-url).

### System Requirements

- An Xcode version that supports your target SDK. The Swift package declares Swift tools version 5.5.

## Install the SDK

Install Backtrace with Swift Package Manager in Xcode or in your package's `Package.swift` file.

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

To initialize `BacktraceClient`, create a `BacktraceCredentials` object with the name of your subdomain and submission token, and supply it to the `BacktraceClient` constructor:

Run this initialization once per app process in `AppDelegate.application(_:didFinishLaunchingWithOptions:)`, or `application:didFinishLaunchingWithOptions:` in Objective-C, before scene connection.

<Tabs groupId="languages">
<TabItem value="swift" label="Swift">

```swift
// provide the name of the subdomain for your Backtrace instance and a submission token
let backtraceCredentials = BacktraceCredentials(submissionUrl: URL(string: "https://submit.backtrace.io/{subdomain-name}/{submission-token}/plcrash")!)
BacktraceClient.shared = try BacktraceClient(credentials: backtraceCredentials)
```

</TabItem>
<TabItem value="objc" label="Objective-C">

```objc
// provide the name of the subdomain for your Backtrace instance and a submission token
BacktraceCredentials *backtraceCredentials = [[BacktraceCredentials alloc] initWithSubmissionUrl: [NSURL URLWithString: @"https://submit.backtrace.io/{subdomain-name}/{submission-token}/plcrash"]];
NSError *initializationError = nil;
BacktraceClient.shared = [[BacktraceClient alloc] initWithCredentials:backtraceCredentials error:&initializationError];
```

</TabItem>
</Tabs>

### OS 27 Scene Lifecycle

UIKit applications built with the OS 27 SDK must adopt the scene-based lifecycle to launch on iOS 27, iPadOS 27, Mac Catalyst 27, and tvOS 27. Follow [Apple's scene-lifecycle migration guide](https://developer.apple.com/documentation/uikit/transitioning-to-the-uikit-scene-based-life-cycle) to configure your host application. Installing or updating Backtrace does not add scene support to your app.

The [Swift iOS](https://github.com/backtrace-labs/backtrace-cocoa/tree/master/Examples/Example-iOS), [Objective-C iOS](https://github.com/backtrace-labs/backtrace-cocoa/tree/master/Examples/Example-iOS-ObjC), and [tvOS](https://github.com/backtrace-labs/backtrace-cocoa/tree/master/Examples/Example-tvOS) examples declare scenes in `UIApplicationSceneManifest`, give each scene delegate ownership of its window, and load the `Main` storyboard through `UISceneStoryboardFile`. The examples use a single scene; scene adoption does not require multi-window support.

Keep Backtrace initialization in the app delegate's launch callback. Do not create a client in `scene(_:willConnectTo:options:)` or each time a scene becomes active. Scene creation, reconnection, and foreground transitions must reuse the process's existing client.

After migration, verify application launch, background and foreground transitions, and scene reconnection. Use the [setup checks](#verify-the-setup) to test crash capture and delivery after relaunch separately from scene setup.

## Upload Debug Symbols

After compiling your application with the new backtrace-cocoa library, make sure symbol files are generated in dSYM format and are uploaded to Backtrace to symbolicate incoming crashes.

For information on how to upload debug symbols, see [Upload Symbols to Your Project](/docs/error-reporting/symbols/upload-symbols-to-project.md).

### Set Debug Symbol Format

When building your iOS game in Xcode, make sure to configure the build settings to generate dSYM files for any build that you want to debug with Backtrace. By default, Xcode may only generate DWARF files.

To generate debug symbols in dSYM format:

1. In Xcode, go to your project target's **Build Settings**.
1. Under **Build Options**, set **Debug Information Format** to **DWARF with dSYM File**.
   <img src={useBaseUrl('img/error-reporting/ios/xcode-set-debug-format.png')} alt="" />

### Find Debug Symbols

To find dSYM files while building the project:

1. In Xcode, build your project.
1. From the **Products** folder, select your iOS app. <br/>
   <img src={useBaseUrl('img/error-reporting/ios/xcode-products.webp')} width="400" alt="" />
1. Right-click, then click **Show in Finder**.
1. Zip all the dSYM files and upload to Backtrace.
   <img src={useBaseUrl('img/error-reporting/ios/finder-dsyms-products.png')} width="600" alt="" />

To find dSYM files while archiving the project:

1. In Xcode, archive your project.
1. To open the Archives organizer, go to **Window > Organizer** and click **Archives**.
1. Select your iOS app, then click **Show in Finder**. dSYMs are stored in a `.xcarchive` file.
   <img src={useBaseUrl('img/error-reporting/ios/xcode-organizer.png')} width="900" alt="" />
1. Right-click, then click **Show Package Contents**.
   <img src={useBaseUrl('img/error-reporting/ios/finder-xcarchive.webp')} width="700" alt="" />
1. Search for the **dSYMs** folder.
1. Zip all the dSYM files and upload to Backtrace. <br/>
   <img src={useBaseUrl('img/error-reporting/ios/finder-dsyms-archive.png')} width="400" alt="" />

## Verify the Setup

At this point, you've installed and setup the Backtrace client to automatically capture exceptions, errors, and crashes in your iOS app.

To test the integration, send an error or exception to your Backtrace instance. By default, reports are suppressed while a debugger is attached. For a native crash test, run without a debugger, trigger the crash, and relaunch the app to submit the pending report. See [Cocoa Report Delivery](/error-reporting/platform-integrations/cocoa/report-delivery/) for startup diagnostics and retry behavior.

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

### Send macOS Exceptions

If you want to catch additional exceptions on macOS which are not forwarded by macOS runtime, set `NSPrincipalClass` to `Backtrace.BacktraceCrashExceptionApplication` in your `Info.plist` file.

Alternatively, you can set:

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
Make sure to use `@try ... @catch` or your app will crash.
:::
