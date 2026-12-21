---
id: private-device-mgmt
title: Managing Private Devices
sidebar_label: Managing Private Devices
---

import useBaseUrl from '@docusaurus/useBaseUrl';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<br/><p><span className="sauceGreen">Private Devices Only</span></p>

Private device management allows an organization admin to view and manage the private devices in an organization via the [Private Device Management](https://app.saucelabs.com/team-management/devices) panel. These features can improve device availability and optimize manual and automation workflows.

- Assign a private device to one or multiple teams.
- Customize a private device to allow apps, system apps, and accounts to persist between sessions.
- Choose which cleaning steps run after each session with [cleaning policies](#cleaning-policies).

:::important

Assigning a private device to specific teams restricts access to only those teams. Organization admins are not affected by this restriction, as they have access to all devices within their organization.
:::

:::note
For more information about managing teams, see [Adding and Deleting Teams](/basics/acct-team-mgmt/adding-deleting-teams).

Private devices are not included in VM or RDC concurrency limits.  
For more details, please see [Managing Concurrency](/basics/acct-team-mgmt/concurrency/managing-concurrency).
:::

## Viewing an Organization’s Private Devices

1. On Sauce Labs, click **ACCOUNT** and then click **Organization Management**.
   <img src={useBaseUrl('img/team-mgmt/team-mgmt-nav.png')} alt="Organization management navigation" width="auto"/>
2. Click the **DEVICES** tab. The devices assigned to your organization will be listed.
   <img src={useBaseUrl('img/team-mgmt/device-mgmt-devices-tab.png')} alt="Devices tab" width="auto"/>

## Assigning a Private Device to Teams
Select multiple devices from the table to assign them to one or more teams. By assigning a private device to teams, you restrict access only to the teams it is assigned to. However, this restriction does not apply to organization admins, who continue to have access to all devices within their organization. To grant access to the device for all teams, remove any current team assignments.

:::note
Any new team assignments will override the existing ones.
:::

1. Select one or more devices you want to assign and then click on the **Assign Device To Team** button.

<img src={useBaseUrl('img/team-mgmt/device-mgmt-devices-select.png')} alt="Assign teams" width="700"/>

2. Select one or more teams from the dropdown menu and then click on the **Next** button.

<img src={useBaseUrl('img/team-mgmt/device-mgmt-team-assign.png')} alt="Assign teams" width="700"/>

3. Preview the new team assignments for each device, with changes from the previous assignment highlighted. 

<img src={useBaseUrl('img/team-mgmt/device-mgmt-team-assign-preview.png')} alt="Assign teams" width="700"/>

4. You can turn off the comparison with the previous assignment to view only the new team assignment.

<img src={useBaseUrl('img/team-mgmt/device-mgmt-team-assign-preview-2.png')} alt="Assign teams" width="700"/>

5. **Confirm** the assignment or go **Back to Edit** the selected devices or teams.

## Customizing Private Devices

1. On Sauce Labs, click **ACCOUNT** and then click **Organization Management**.
2. On the **DEVICES** tab, click the Pencil icon under the **Action** column of the device.

   <img src={useBaseUrl('img/team-mgmt/device-mgmt-device-edit.png')} alt="DEVICES tab with the Pencil icon of a device highlighted" width="900"/>

3. The **Device Management** dialog shows the device's [cleaning policy](#cleaning-policies). Each setting is next to the cleaning step that uses it:
   - **App Allowlist**: under **EXCEPTIONS KEPT ON DEVICE**, next to **Uninstall customer-installed apps**.
   - **Skip Cleaning Folders/Files** (Android): next to **Delete files**.
   - **Account Allowlist**: on iOS, next to **Sign out of Apple ID**. On Android, under **Other settings**.
   - **System App Allowlist** and **Apple Pay Support** (iOS): under **Other settings**.

   <img src={useBaseUrl('img/team-mgmt/device-mgmt-device-edit-modal.png')} alt="Device Management dialog of an Android device with Skip Cleaning Folders/Files next to Delete files and the Account Allowlist under Other settings highlighted" width="900"/>

4. Click **Apply**. The settings are saved as the device's own policy. See [Setting a Device Policy](#setting-a-device-policy).

### App Allowlist {#app-allow-list}
The [device cleaning process](/mobile-apps/real-device-cleaning) will remove apps installed from [Sauce Storage](/mobile-apps/app-storage) and the App Store/Play Store between sessions. To have installed apps and app data persist between sessions, update this setting for each of the application identifiers. This might be the app you are testing or dependent apps, e.g. MFA app, Microsoft Authenticator, etc.

:::important
This setting does **NOT** install the app. You must manually or via automation install the desired version of the matching app.

- For iOS devices, use the Bundle ID.
  - [How to find the bundle ID on a Sauce Labs device](/basics/acct-team-mgmt/private-device-mgmt-find-bundle-id)
- For Android devices, use the package name.

`com.google.chrome.ios`  
`com.apps.app1`  
`com.ios.app2`  

*Multiple entries must be comma-separated. There is an upper limit of 100 entries for this list.*
:::

### System App Allowlist (iOS) {#system-app-allow-list-ios}

Certain iOS preinstalled apps are hidden by default, e.g. Messages, Mail, Notes. To access iOS preinstalled applications, add the bundle ID for each app.

:::important
For a list of native iPhone and iPad apps and their corresponding bundle IDs, please follow the reference link below.  
https://support.apple.com/en-gb/guide/deployment/depece748c41/web

`com.apple.MobileSMS`
`com.apple.mobilenotes`

*Multiple entries must be comma-separated. There is an upper limit of 100 entries for this list.*
:::

### Account Allowlist {#account-allow-list}

Update this setting for each account email to preserve store and payment account sign-ins between sessions.

- Google accounts signed in to the Play Store/Google Pay/In-App Purchase can be preserved between sessions.
- Apple IDs signed in to the device and App Store/TestFlight/Apple Pay/In-App Purchase can be preserved between sessions.

:::important
`account1@mydomain.com`  
`account2@mydomain.com`  

*Multiple entries must be comma-separated. There is an upper limit of 100 entries for this list.*
:::

### Skip Cleaning Folders/Files (Android) {#retain-foldersfilepath-android}

You have the option to retain specific filepaths or folders on your private Android devices between sessions. 
This feature ensures that selected data remains intact during the device cleaning process.

- Filepaths or folders associated with specific applications can be retained.
- This is especially useful for retaining data that is crucial for continuous testing or for maintaining certain app states.

You can specify multiple folders (comma-separated) ensuring that their contents are retained between sessions:

![private-device-skip-folder.png](..%2F..%2Fassets%2Fprivate-device-skip-folder.png)

:::note
You can only retain specific folders created inside tmp. You cannot retain the whole tmp folder.
Valid: `/data/local/tmp/retain`
Invalid path: `/data/local/tmp/`
:::

:::important
`/data/com.wavelink.velocity/files`  
`/com.my.app/data/temp/folder`

*Multiple entries must be comma-separated. There is an upper limit of 100 entries for this list.*
:::

### Apple Pay Support {#enable-apple-pay}

Enable this setting to test Apple Pay. This will persist assistive touch on the device, which is required to confirm payment.
Send us a support ticket to set up Confirm with AssistiveTouch on your device. This requires manual intervention from our side.

:::important
This feature **requires** the following allowlists on the same device:

- **Account Allowlist**: your Apple sandbox tester account, so that it stays signed in after cleaning.
- **System App Allowlist**: `com.apple.Passbook`, the Wallet app.

Confirming a payment also needs **Confirm with AssistiveTouch** on the device, which only the Sauce Labs team can enable (support ticket).

See [Testing Apple Pay](/mobile-apps/live-testing/testing-apple-pay) for the full setup.
:::

## Cleaning Policies

After every session, Sauce Labs cleans the device to an initial state to ensure deterministic test runs (see [Real Device Cleaning Process](/mobile-apps/real-device-cleaning)). Cleaning policies let organization admins choose which cleaning steps run on their private devices. Skipping the steps you don't need gets devices ready for the next session sooner, and keeps data you want to reuse between sessions.

:::note
Configurable Cleaning is on for all organizations. Only organization admins can view and change cleaning policies.
:::

Each policy applies to one operating system, Android or iOS. A device follows its own policy (a device policy) if it has one, otherwise the organization policy for its operating system. Without either, it's cleaned as described in [Real Device Cleaning Process](/mobile-apps/real-device-cleaning).

When Configurable Cleaning was turned on, Sauce Labs made your policies from your device settings, so your devices kept the cleaning they had. These policies are usually shown as **Custom**. Devices whose settings differed from the rest got their own policy.

### Choosing Your Organization Policy

Until an organization admin chooses the organization policy for both Android and iOS, the **Choose a cleaning policy for your private devices** box is shown at the top of the **DEVICES** tab on the **Organization Management** page, in place of the [Organization Cleaning Policy banner](#organization-cleaning-policy-banner). It asks about each operating system whose organization policy isn't chosen yet, even one your organization has no devices of. If only one is left, the box names it, for example **Choose a cleaning policy for your iOS private devices**. A policy that Sauce Labs made from your device settings doesn't count as chosen.

:::important
On January 31, 2027, every organization policy that hasn't been chosen changes to **Fast cleaning**. Device policies don't change. To keep the cleaning your devices have today, or to pick another preset, choose your organization policy before then.
:::

1. On Sauce Labs, click **ACCOUNT** and then click **Organization Management**.
2. Click the **DEVICES** tab.
3. In the **Choose a cleaning policy for your private devices** box, select **Fast cleaning**, **Full clean** or **Custom**. The **Current** label marks the preset of your organization policy today, for example **Current for Android**. To see every step of each preset first, click **Compare all steps**.
4. Click **Confirm Fast cleaning** or **Confirm Full clean**. The preset is saved as the organization policy of each operating system listed after **Applies to**, below the cards. Your allowlists and other settings are kept.

   To choose the steps one by one, select **Custom** and click **Customize steps** instead. The **Organization Cleaning Policy** dialog opens with **Custom** selected. Set the steps. If both operating systems are listed, click **Next: iOS** (or **Next: Android**) and choose a preset for the other one too. Then click **Apply**.

Once both operating systems have a chosen policy, the box is replaced by the **Organization Cleaning Policy** banner. Saving the organization policy in the **Organization Cleaning Policy** dialog also counts as choosing it.

### Organization Cleaning Policy Banner

Once your organization policies are chosen, the **Organization Cleaning Policy** banner is shown at the top of the **DEVICES** tab on the **Organization Management** page.

<img src={useBaseUrl('img/team-mgmt/cleaning-policy-org-banner.png')} alt="Organization Cleaning Policy banner with an Android policy label, an iOS policy label, and the View link" width="700"/>

The banner shows the preset of the organization policy for each operating system, for example **Android: Custom**. To open the organization policy, click **View**, highlighted in the image above.

### Presets

Every policy starts from a preset. The presets are shown as three cards at the top of the policy dialog. Select a card to apply its steps, and then change individual steps if you need to.

| Preset | Steps that run |
| --- | --- |
| **Fast cleaning** | Only the steps marked **Yes** in the **In Fast cleaning** column of [Cleaning Steps](#cleaning-steps). It removes the apps from the last session and deletes files. On iOS, it also deletes saved passwords, signs out of the Apple ID, and resets the language. Sauce Labs recommends this preset. |
| **Full clean** | Every cleaning step. Slowest. |
| **Custom** | The steps you turn on individually. Changing any step of Fast cleaning or Full clean selects **Custom**. |

While you [choose your organization policy](#choosing-your-organization-policy), **Fast cleaning** is marked **Recommended**, and the preset of your organization policy today is marked **Current**.

### Policy Dialog

The organization policy and the device policies are edited in the same kind of dialog.

<img src={useBaseUrl('img/team-mgmt/cleaning-policy-presets.png')} alt="Device Management dialog with Fast cleaning selected, 2 of 10 steps running, and the App Allowlist exceptions filled in" width="900"/>

The numbers in the image match the table below.

| # | Item | Description |
| --- | --- | --- |
| 1 | **Preset cards** | See [Presets](#presets). |
| 2 | **CLEANING STEPS AFTER EACH SESSION** | The steps for the selected operating system, and how many of them run. See [Cleaning Steps](#cleaning-steps). |
| 3 | **Turn all on** | Turns on every step. |
| 4 | **EXCEPTIONS KEPT ON DEVICE** | What the step keeps on the device, for example the apps to keep. Type entries separated by commas and press **Enter**. Each list holds up to 100 entries. |
| 5 | **RUN AFTER SESSION** | Whether the step runs after every session. |
| 6 | **Cancel** / **Apply** | **Apply** saves the policy. |

Below the steps, **Other settings** lists the settings that are not cleaning steps. See [Other Settings](#other-settings).

### Setting the Organization Policy

The organization policy applies to every private device of that operating system that has no policy of its own, including devices added to your organization later.

1. On Sauce Labs, click **ACCOUNT** and then click **Organization Management**.
2. Click the **DEVICES** tab.
3. In the **Organization Cleaning Policy** banner, click **View**. If the **Choose a cleaning policy for your private devices** box is shown instead, click **Compare all steps**. The **Organization Cleaning Policy** dialog opens.
4. Select **Android** or **iOS**.
5. Select a preset card, or turn individual steps on or off with the toggles in the **RUN AFTER SESSION** column. To run every step, click **Turn all on**.
6. Under **EXCEPTIONS KEPT ON DEVICE**, add the entries you want to keep on the device, such as apps or folders.
7. Click **Apply**. Each operating system you changed is saved.

### Cleaning Column

The **Cleaning** column of the **DEVICES** tab shows which policy each device follows, and its preset:

| Cleaning column | Meaning |
| --- | --- |
| **Org policy: Fast cleaning** (gray) | The device follows the organization policy. |
| **Fast cleaning** (orange) | The device has its own policy. |

<img src={useBaseUrl('img/team-mgmt/cleaning-policy-column.png')} alt="DEVICES tab with the Cleaning column and the Pencil icon highlighted" width="700"/>

The **App Allowlist**, **System App Allowlist**, **Account Allowlist**, **Skip Cleaning Folders/Files** and **Apple Pay** columns show the values of the policy the device follows.

### Setting a Device Policy

A device policy replaces the organization policy for one device. The device keeps its own policy when the organization policy changes later.

1. On the **DEVICES** tab, click the Pencil icon under the **Action** column of the device, highlighted in the image in [Cleaning Column](#cleaning-column). The **Device Management** dialog opens.
2. The sentence at the top of the dialog says whether the device has its own policy or follows the organization policy.

   <img src={useBaseUrl('img/team-mgmt/cleaning-policy-device-modal.png')} alt="Device Management dialog for a device with its own policy, showing the Use organization policy link and the Full clean preset" width="900"/>

3. Select a preset card, turn individual steps on or off, or edit the exceptions.
4. Click **Apply**. The steps are saved as the device's own policy.

To make a device follow the organization policy again, open its **Device Management** dialog and click **Use organization policy**, highlighted in the image above. The device policy is removed right away, without clicking **Apply**.

Changing a device's allowlists, Skip Cleaning Folders/Files or Apple Pay Support with the [API](#private-device-management-api) also saves them as the device's own policy: a copy of the policy it followed, with your changes.

### Setting a Policy for Several Devices

1. On the **DEVICES** tab, select the devices.
2. Click **Set cleaning policy**.
3. Select a preset card, turn individual steps on or off, or edit the exceptions. If you selected Android and iOS devices, click **Next: iOS** (or **Next: Android**) to set the policy for the other operating system.
4. Click **Apply**. The policy replaces any policy the selected devices have of their own.

To make the selected devices follow the organization policy again, click **Use organization policy** instead of **Set cleaning policy**, and then click **Use organization policy** in the dialog that opens.

### Cleaning Steps

**In Fast cleaning** shows the steps the **Fast cleaning** preset runs. **Full clean** runs every step.

#### Android

| Step | What it does | In Fast cleaning | Exceptions kept on device |
| --- | --- | --- | --- |
| Uninstall customer-installed apps | Uninstalls every app you or your tests installed, except the ones in your App Allowlist, and then checks that none of them is left. Cleaning fails if one is left. | Yes | App Allowlist |
| Delete files | Deletes the files saved on the device, such as downloads. | Yes | Skip Cleaning Folders/Files |
| Reset device settings | Sets system settings, such as font size, autofill, and text-to-speech, back to their defaults. | No | |
| Reset locale and country | Sets the device's locale and country back to the data center's defaults, clears the clipboard, and sets a black wallpaper. | No | |
| Reset time zone | Turns automatic date and time back on and sets the time zone back to the data center's. | No | |
| Reset navigation mode | Sets navigation back to its default: three buttons on Samsung devices, gestures on others. | No | |
| Clear alarms, clipboard, browser, and launcher data | Deletes alarms, browser data, and home screen changes, and the clipboard contents on Samsung devices. | No | |
| Enable high-accuracy location | Turns high-accuracy location back on, so apps get precise locations. | No | |
| Reset mock GPS location | Sets the GPS location back to the data center's location. | No | |
| Delete contacts | Deletes all contacts and contact groups, including those of the accounts signed in on the device. | No | |

#### iOS

| Step | What it does | In Fast cleaning | Exceptions kept on device |
| --- | --- | --- | --- |
| Uninstall customer-installed apps | Uninstalls every app you or your tests installed, except the ones in your App Allowlist. It also signs out of Google Chrome before removing it. | Yes | App Allowlist |
| Delete files | Deletes the files saved on the device, such as downloads. | Yes | |
| Delete saved passwords | Deletes the passwords saved in Settings, on iOS 17 and earlier. | Yes | |
| Sign out of Apple ID | Signs out of the Apple ID, unless it's in your Account Allowlist. | Yes | Account Allowlist |
| Reset language | Sets the device's language back to the data center's default. | Yes | |
| Reset locale | Sets the device's locale back to the data center's default. | No | |
| Reset time zone | Turns automatic date and time back on and sets the time zone back to the data center's. | No | |
| Clear Safari history and website data | Clears Safari's history and website data, such as cookies, and turns JavaScript and Web Inspector back on. | No | |
| Reset Safari website permissions | Sets websites' access to the camera, microphone, and location back to Ask. | No | |
| Reset Safari settings | Turns JavaScript and Web Inspector back on in Safari's settings when **Clear Safari history and website data** doesn't run, because it's off or Safari wasn't used during the session. | No | |
| Delete reminders | Deletes all reminders. | No | |
| Delete contacts | Deletes all contacts and contact groups, including those of the accounts signed in on the device. | No | |
| Delete all photos | Deletes all photos in the Photos app. | No | |
| Clear Wallet | Removes the cards and passes in Wallet. | No | |
| Reset mock GPS location | Sets the GPS location back to the data center's location. | No | |

:::note
The exceptions are kept only while their step runs. For example, the App Allowlist has no effect while **Uninstall customer-installed apps** is off, because no apps are removed. While a step is off, the dialog shows a dash (**—**) in place of its exceptions.
:::

#### Other Settings

**Other settings**, below the steps, lists the settings that aren't tied to a cleaning step:

- **Account Allowlist** (Android): see [Account Allowlist](#account-allow-list).
- **System App Allowlist** (iOS): see [System App Allowlist (iOS)](#system-app-allow-list-ios).
- **Apple Pay Support** (iOS): see [Apple Pay Support](#enable-apple-pay).

## Private Device Management API
Manage your private real devices with our [Device Management API endpoints](pathname:///dev/api/rdc/#tag/private-real-device-management/GET/v1/rdc/device-management/devices)
to obtain device information, assign devices to specific teams, and update device settings efficiently. 

:::note
With Configurable Cleaning, the device settings are part of your [cleaning policies](#cleaning-policies):

- Updating a device's settings saves them in the device's own policy. If the device followed the organization policy, it gets its own policy: a copy of the organization policy with your changes. It no longer follows later changes to the organization policy.
- The settings returned for each device are those of the policy it follows.
:::
