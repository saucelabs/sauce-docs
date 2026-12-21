---
id: testing-apple-pay
title: Testing Apple Pay
sidebar_label: Testing Apple Pay
description: Learn how to test Apple Pay in your iOS app on Sauce Labs real private devices with live testing, Appium, XCUITest, and XCTest.
---

import useBaseUrl from '@docusaurus/useBaseUrl';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Apple Pay is a mobile payment and digital wallet service developed by Apple Inc. It allows you to make payments using your Apple devices, including iPhones and iPads. Testing Apple Pay can be challenging because Apple requires a passcode, a card in the Wallet app, and an app signed with your own developer certificate. Sauce Labs supports Apple Pay testing on real private devices in live testing, Appium, XCUITest, and XCTest.

## What You'll Need

- A Sauce Labs account ([Log in](https://accounts.saucelabs.com/am/XUI/#login/) or sign up for a [free trial license](https://saucelabs.com/sign-up)).
- A native iOS or iPadOS app with the [Apple Pay entitlement](https://developer.apple.com/documentation/passkit/apple_pay/setting_up_apple_pay_requirements), built with your Apple developer certificate (see [Apple Certificates](#apple-certificates)).
- A [private device](/mobile-apps/supported-devices/#private-device-cloud) with Apple Pay enabled. To access our private device cloud and Apple Pay, contact your Sauce Labs account executive or our support team.
- An [Apple sandbox tester account](https://developer.apple.com/help/app-store-connect/test-in-app-purchases/create-a-sandbox-apple-account) and the [Apple Pay sandbox test cards](https://developer.apple.com/apple-pay/sandbox-testing/).

## Key Specs

|                          |  Supported  | Not Supported |
| :----------------------- | :---------: | :-----------: |
| **Device Type**          |             |               |
| iOS private real devices | &checkmark; |               |
| iOS public real devices  |             |   &#x2715;    |
| iOS Simulators           |   Limited   |               |
|                          |             |               |
| **Test Type**            |             |               |
| Live Testing             | &checkmark; |               |
| Appium                   | &checkmark; |               |
| XCUITest                 | &checkmark; |               |
| XCTest                   | &checkmark; |               |

:::caution iOS Simulators
There are important differences between the Apple Pay Real Device and Simulator flow. The Simulator has the following limitations:

- It is focused on the front-end integration of Apple Pay and does not test the back-end integration.
- You **can't** add cards to the wallet, meaning:
  - No Apple Pay Sandbox Testing cards.
  - No real credit cards.
- You **can't** test the Apple Pay in-web flow.
- You **can** test the Apple Pay in-app flow, but the Apple Pay in-app flow will not work the same as with Real Devices. It won't return a payment token and will not properly process your payment. In addition to this, it automatically provides simulated cards for all the supported payment networks.

:::

## Apple Certificates

Apple certificates are used to ensure security in their systems, and they are much more strict about them than Android. This level of security makes certificates a very complex part of making Apple Pay work with devices in a cloud.

To give you an example, Android apps can be installed without any specific signing on whatever real device you want. With Apple you have two options. Either you add a remote device to your developer certificate and the provisioning profile, so you are allowed to install the app on that specific device. Or you use an enterprise certificate, where the Apple device that has that certificate installed allows you to install the app. When you install an iOS app on a device, we re-sign the app with a Sauce Labs enterprise certificate so you can install your app on all Sauce Labs public and private devices.

:::note
Apple Pay has a limitation that it cannot work with an enterprise certificate. You need to use the developer certificate where the device has been added to the provisioning profile to make this work. This can only be done for Sauce Labs private devices on which you have disabled the instrumentation.
:::

## Set Up Your Private Device

You set up the device once. Everything below survives the [device cleaning](/mobile-apps/real-device-cleaning) that runs after every session, except the card in the Wallet app (see [What Happens After Each Session](#what-happens-after-each-session)).

### Step 1: Configure the Device Settings

1. On Sauce Labs, click **ACCOUNT** and then click **Organization Management**.
2. On the **DEVICES** tab, click the pencil icon in the **Action** column of your private device.
3. The **Device Management** dialog shows the device's [cleaning policy](/basics/acct-team-mgmt/private-device-mgmt/#cleaning-policies). Set the following and then click **Apply**:
   - **Account Allowlist**: add your Apple sandbox tester account so that it stays signed in after cleaning. It's under **EXCEPTIONS KEPT ON DEVICE**, next to **Sign out of Apple ID**. If that step is off, the account isn't signed out, and the dialog shows a dash (**—**) instead.
   - **System App Allowlist**: add `com.apple.Passbook` (the Wallet app). It's under **Other settings**.
   - **Apple Pay Support**: turn it **On**, under **Other settings**. This keeps AssistiveTouch enabled on the device, which is required to confirm a payment.
   - **App Allowlist**: add the bundle ID of your app if you want to keep it installed between sessions. It's next to **Uninstall customer-installed apps**, at the top of the steps.

   <img src={useBaseUrl('img/live-testing/apple-pay-device-settings.png')} alt="Device Management dialog with the Account Allowlist next to Sign out of Apple ID, the System App Allowlist, Apple Pay Support and Apply highlighted" width="900"/>

   **Apply** saves these settings as the device's own policy. See [Private Device Management](/basics/acct-team-mgmt/private-device-mgmt/#enable-apple-pay) for details.

:::note
Confirming a payment with AssistiveTouch requires the **Confirm with AssistiveTouch** setting on the device, which can only be enabled by a physical double click of the side button. Send us a support ticket with the device name and we set it up for you.
:::

### Step 2: Build Your App With the Device in Your Provisioning Profile

1. **Follow Apple's steps to enable Apple Pay** (see [Setting Up Apple Pay Requirements](https://developer.apple.com/documentation/passkit/apple_pay/setting_up_apple_pay_requirements)). Apple is strict about certificates, so they require you to follow very specific steps:
   1. Set up Apple Pay integration in your app.
   2. Register the Merchant ID in your Apple developer account.
   3. Set up an Apple sandbox tester account (see [Create a sandbox tester account](https://developer.apple.com/help/app-store-connect/test-in-app-purchases/create-a-sandbox-apple-account) for more information).
2. **Add your private device to your developer certificate**. Add the device and its UDID to the device list of your [Apple developer account](https://developer.apple.com/account/resources/). You can get the UDID of your private device by contacting your Sauce Labs CSM.

   <img src={useBaseUrl('img/live-testing/apple-pay-2.png')} alt="Apple Pay setup - Xcode shows the device is not registered" width="550"/>

   <img src={useBaseUrl('img/live-testing/apple-pay-3.png')} alt="Apple Pay setup - Xcode signing with the registered device" width="450"/>

3. **Build your app** with the updated provisioning profile.

### Step 3: Upload Your App and Disable Instrumentation

Sauce Labs re-signs apps with an enterprise certificate by default. Apple Pay does not work with the enterprise certificate, so you need to instruct Sauce Labs to not re-sign the app when it is installed.

1. On Sauce Labs, click **LIVE** and then click **Mobile App**. Upload your app if you have not done so yet.
2. Hover over the app row and then click **Settings**.

   <img src={useBaseUrl('img/live-testing/apple-pay-9.png')} alt="Apple Pay setup - Settings" width="650"/>

   <img src={useBaseUrl('img/live-testing/apple-pay-10.png')} alt="Apple Pay setup - Settings" width="650"/>

3. Under **Default settings**, toggle **Instrumentation** to **Disabled** and enable **Device Passcode**.

   <img src={useBaseUrl('img/live-testing/apple-pay-11.png')} alt="Apple Pay setup - Disable instrumentation" width="350"/>

   Disabling instrumentation allows the app to use the developer certificate and provisioning profile that you used when you built the app. Enabling **Device Passcode** sets the passcode `089675` on the device at the start of every session with this app. Apple requires a passcode before a card can be added to the Wallet app.

:::note
Disabling re-signing will break the installation of the app on public devices. The app will only be allowed to be installed on private devices that have been added to the developer certificate and provisioning profile.
:::

### Step 4: Sign In and Add a Sandbox Card

1. Start a live test with your app on the private device (see [Live Testing](#live-testing)).
2. On the device, go to **Settings** > **Apple Account**, tap **Sign in Manually**, and sign in with your Apple sandbox tester account. If Apple asks for two-factor authentication, choose your preferred method. When prompted for the device passcode, enter `089675`.

   <img src={useBaseUrl('img/live-testing/apple-pay-sign-in.png')} alt="Apple Pay setup - Sign in manually with the sandbox account" width="250"/>

3. On your device, go to **Wallet** and tap the plus sign.

   <img src={useBaseUrl('img/live-testing/apple-pay-wallet-add.png')} alt="Apple Pay setup - Wallet app with the add button" width="250"/>

4. Choose **Debit or Credit Card**, tap **Continue**, and then tap **Enter Card Details Manually**. Use the card information on Apple's [Sandbox Testing](https://developer.apple.com/apple-pay/sandbox-testing/) page.

   <img src={useBaseUrl('img/live-testing/apple-pay-wallet-card-type.png')} alt="Apple Pay setup - Debit or Credit Card" width="250"/>

   <img src={useBaseUrl('img/live-testing/apple-pay-wallet-manual.png')} alt="Apple Pay setup - Enter Card Details Manually" width="250"/>

   :::note
   Apple prevents the screen recording of the card number, expiration date, and security code fields, so the device keyboard and the text you type are hidden in the live test. Type the values on your physical keyboard.
   :::

5. Accept the terms and conditions and wait for the card to be activated.

   <img src={useBaseUrl('img/live-testing/apple-pay-wallet-card-added.png')} alt="Apple Pay setup - Card Added" width="250"/>

6. On the device, go to **Settings** > **Accessibility** > **Touch** > **AssistiveTouch**, tap **Customize Top Level Menu**, tap the plus icon, scroll down to **System**, and then tap **Pay**.

   <img src={useBaseUrl('img/live-testing/apple-pay-assistivetouch-menu.png')} alt="Apple Pay setup - AssistiveTouch Customize Top Level Menu" width="250"/>

   <img src={useBaseUrl('img/live-testing/apple-pay-assistivetouch-pay.png')} alt="Apple Pay setup - Pay in the System list" width="250"/>

:::note
The **Pay** icon is only available when a card is in the Wallet app and **Confirm with AssistiveTouch** is enabled on the device.
:::

## What Happens After Each Session

Sauce Labs cleans the device after every session. For Apple Pay this means:

- The device passcode is removed. Because Apple ties the cards in the Wallet app to the passcode, the cards are removed as well.
- The sandbox Apple account stays signed in (Account Allowlist), the Wallet app stays installed (System App Allowlist), and AssistiveTouch with the **Pay** icon stays enabled (Apple Pay Support).

At the start of the next session, the passcode is set again by the **Device Passcode** app setting, and you re-add the card from **Previous Cards**:

1. In **Wallet**, tap the plus sign, tap **Previous Cards**, select the card you added before, and then tap **Continue**.

   <img src={useBaseUrl('img/live-testing/apple-pay-previous-cards.png')} alt="Apple Pay - Previous Cards" width="250"/>

2. On the **Add Card** screen, tap **Next**, and then enter the passcode `089675` when prompted. The card is active again after a few seconds.

   <img src={useBaseUrl('img/live-testing/apple-pay-previous-cards-next.png')} alt="Apple Pay - Add Card, Next" width="250"/>

Alternatively, trigger the payment in your app and select **Add a Payment Card** on the Apple Pay sheet, which opens the same **Previous Cards** list.

<img src={useBaseUrl('img/live-testing/apple-pay-sheet-add-card.png')} alt="Apple Pay sheet - Add a Payment Card" width="350"/>

:::note
Leave the **Clear Wallet** step of your [cleaning policy](/basics/acct-team-mgmt/private-device-mgmt/#cleaning-policies) off, which is the default. It is not needed, the passcode removal already clears the cards.
:::

## Live Testing

1. On Sauce Labs, click **LIVE** and then click **Mobile App**, hover over your app, and then click **Choose Device**.
2. Select your private device and click **Launch**. The passcode is set during the session start. You can check it in the left toolbar under **Device Settings** > **Passcode**.

   <img src={useBaseUrl('img/live-testing/apple-pay-live-passcode.png')} alt="Live test - Device Settings with Passcode on" width="450"/>

3. Re-add the card from **Previous Cards** (see [What Happens After Each Session](#what-happens-after-each-session)).
4. In your app, trigger the payment. The Apple Pay sheet with your card appears.

   <img src={useBaseUrl('img/live-testing/apple-pay-sheet.png')} alt="Apple Pay sheet with Confirm with AssistiveTouch" width="250"/>

5. Tap the AssistiveTouch button, tap **Pay**, and then tap **Confirm Pay**.

   <img src={useBaseUrl('img/live-testing/apple-pay-assistivetouch-pay-button.png')} alt="AssistiveTouch menu - Pay" width="250"/>

   <img src={useBaseUrl('img/live-testing/apple-pay-confirm.png')} alt="AssistiveTouch menu - Confirm Pay" width="250"/>

6. When prompted for the passcode, enter `089675`.

   <img src={useBaseUrl('img/live-testing/apple-pay-pay-with-passcode.png')} alt="Pay with Passcode" width="250"/>

   <img src={useBaseUrl('img/live-testing/apple-pay-done.png')} alt="Apple Pay - Done" width="250"/>

## Appium

Apple Pay can be used with Appium automation, in both browser and mobile app testing. Enable **Device Passcode** in the app settings as described in [Step 3](#step-3-upload-your-app-and-disable-instrumentation), re-add the card in your test setup, and then call the following Sauce-specific Appium command whenever an Apple Pay sheet is visible on screen:

```python
driver.execute_script("sauce:applepay=089675")
```

This will automatically confirm the Apple Pay transaction using AssistiveTouch, entering the passcode when required. Using this method is more reliable than automating AssistiveTouch from the Appium script itself, as it does not require context switching.

:::note
Apple Pay automation is supported on devices running iOS 15 to 26.
:::

## XCUITest and XCTest

:::caution
The **Device Passcode** app setting is applied to live and Appium sessions only. Until it is applied to XCUITest and XCTest runs as well, the card cannot be re-added from the test, so Apple Pay in native runs is not available yet. Contact your Sauce Labs CSM for the current status.
:::

With `saucectl`, run your XCUITest or XCTest suite on the private device with resigning disabled, and confirm the payment from your test code through AssistiveTouch.

1. Enable **Device Passcode** and disable **Instrumentation** in the app settings as described in [Step 3](#step-3-upload-your-app-and-disable-instrumentation).
2. In your `saucectl` configuration, select the private device by its ID and disable resigning:

   ```yaml
   xcuitest:
     app: ./apps/MyApp.ipa
     testApp: ./apps/MyAppUITests-Runner.ipa
   suites:
     - name: "Apple Pay"
       appSettings:
         resigningEnabled: false
       devices:
         - id: iPhone_15_private_us
   ```

   For an XCTest plan, use `kind: xctest` with the same `appSettings` (see [XCTest Configuration](/mobile-apps/automated-testing/espresso-xcuitest/xctest-config/#appsettings)).

3. In your test, re-add the card from **Previous Cards** before the payment flow, trigger the payment in your app, and then confirm the Apple Pay sheet with AssistiveTouch. The AssistiveTouch menu and the passcode screen belong to system processes, so your test interacts with them through their bundle identifiers:

   ```swift
   func confirmApplePay(passcode: String = "089675") {
       let assistiveTouch = XCUIApplication(bundleIdentifier: "com.apple.assistivetouchd")
       let menuButton = assistiveTouch.otherElements["AssistiveTouchNubbit"]
       XCTAssertTrue(menuButton.waitForExistence(timeout: 5), "AssistiveTouch is not enabled on the device")
       menuButton.tap()
       assistiveTouch.otherElements["Pay"].tap()
       assistiveTouch.otherElements["Confirm Pay"].tap()

       let springboard = XCUIApplication(bundleIdentifier: "com.apple.springboard")
       let passcodeField = springboard.secureTextFields.firstMatch
       XCTAssertTrue(passcodeField.waitForExistence(timeout: 5), "Passcode screen did not appear")
       passcodeField.tap()
       passcodeField.typeText(passcode)
   }
   ```

   Call `confirmApplePay()` as soon as the Apple Pay sheet is visible. The sheet closes after Apple processes the payment.

:::note
The `sauce:applepay` command is only available in Appium sessions. In XCUITest and XCTest runs your test code performs the confirmation.
:::

## Troubleshooting

| Symptom                                                | Cause                                                                        | Fix                                                                                                |
| :----------------------------------------------------- | :--------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------- |
| The **Pay** icon is missing in the AssistiveTouch menu | No card in the Wallet app, or **Confirm with AssistiveTouch** is not enabled | Re-add the card from **Previous Cards**; open a support ticket for **Confirm with AssistiveTouch** |
| The app fails to install                               | The device UDID is not in the provisioning profile                           | Rebuild the app with the device in the provisioning profile                                        |
| The Apple Pay sheet does not open                      | The app was re-signed with the Sauce Labs enterprise certificate             | Disable **Instrumentation** in the app settings                                                    |
| The Wallet app refuses to add a card                   | No device passcode                                                           | Enable **Device Passcode** in the app settings                                                     |
| The Apple Pay sheet shows no card                      | The device was cleaned after the previous session                            | Re-add the card from **Previous Cards**                                                            |
| The sandbox account is signed out                      | The account is not in the **Account Allowlist**                              | Add the account to the allowlist in the device settings                                            |
