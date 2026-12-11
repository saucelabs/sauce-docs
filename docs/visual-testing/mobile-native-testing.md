---
id: mobile-native-testing
title: Mobile Native Testing
sidebar_label: Mobile Native Testing
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import useBaseUrl from '@docusaurus/useBaseUrl';

In addition to website testing, Sauce Visual also supports testing of native apps:
- Android and iOS apps with Appium.
- Android apps with Espresso. See [Espresso Integration](/visual-testing/integrations/espresso/).
- iOS, iPadOS, tvOS, and macOS apps with XCUITest. See [XCUITest Integration](/visual-testing/integrations/xcuitest/).

In principle, the process is the same as writing a visual test for a website, except that instead of a website, a mobile native app needs to be specified in the capabilities.

Check [our examples](https://github.com/saucelabs/visual-examples/) to see visual for mobile native in action.


## Best Practices

When writing a visual test for mobile apps, we recommend the following:
- Explicitly control "dark mode" / "light mode" before taking visual snapshots, so snapshots are either always taken in dark or light mode, but not mixed.
- Explicitly specify a single device and OS version for testing. You may run the same test suite on various devices, but don't use wildcards in device names (dynamic device allocation).
- We strongly recommend disabling all notifications before your visual test start. Otherwise, system notifications might impact a visual snapshot. 


## Limitations

Native full-page screenshots are currently in beta and may have unexpected behavior.
Identified limitations:
- Slow screenshot capture
- 1 pixel shifts in the screenshot (iOS tablets only)
- Ignoring and clipping limited to elements within `scrollElement` (iOS only)
- Sticky elements missing at the bottom of the screen


## Integrations

Learn more about native full-page options on the integration pages:
<ul>
  <li><a href="/visual-testing/integrations/java/#full-page-screenshots">Java</a></li>
  <li><a href="/visual-testing/integrations/webdriverio/#full-page-screenshots">WebdriverIO</a></li>
  <li><a href="/visual-testing/integrations/espresso/#full-page-screenshots">Espresso</a></li>
  <li><a href="/visual-testing/integrations/xcuitest/#full-page-screenshots">XCUITest</a></li>
</ul>
