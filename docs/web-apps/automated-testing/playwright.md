---
id: playwright
title: Playwright on Sauce Labs
sidebar_label: Using Playwright
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import useBaseUrl from '@docusaurus/useBaseUrl';

[Playwright](https://github.com/microsoft/playwright) is a testing framework that you can use to test your web apps remotely on Sauce Labs Cloud using the [`saucectl` CLI](/dev/cli/saucectl).

:::tip New: Native Playwright (Beta)
You can now run your existing Playwright tests on Sauce Labs browsers from your own machine or CI, in any Playwright
language, with no changes to your test code. With the Playwright SDK, each test appears in Sauce Labs with its own
status and video. The SDK is available for Python, and SDKs for JavaScript, TypeScript, Java, and .NET are coming
soon. See [Native Playwright](/web-apps/automated-testing/playwright/native).
:::

## Supported Languages

JavaScript and TypeScript are supported out of the box with `saucectl`.
Python (with the [Playwright SDK](/web-apps/automated-testing/playwright/sdk)), Java, and .NET are
supported with [Native Playwright](/web-apps/automated-testing/playwright/native) (Beta).
Cucumber.js is not directly supported by Playwright. However, Playwright can be used as the backing automation framework. See [this setup guide](cucumberjs-playwright/quickstart.md) for more information.

## System Requirements

Supported OS:

- Windows 10 / Windows 11
- macOS 12+
- Linux

## Supported Testing Platforms

Sauce Labs supports the following test configurations for Playwright with `saucectl`. For Native Playwright, see
[Native Playwright: Supported Platforms](/web-apps/automated-testing/playwright/native#supported-platforms).

<!-- vale sauce.DateFormat = NO -->
<table id="table-fw">
  <tr>
    <th>Playwright Version</th>
    <th>Node.js Version</th>
    <th width="10%">Supports Configurable Node.js</th>
    <th width="20%">Supported Platforms</th>
    <th width="30%">Supported Browsers</th>
    <th width="30%">End of Life</th>
  </tr>
    <tbody>
      <tr>
        <td rowspan='2'>1.65.2</td>
        <td rowspan='2'>24</td>
        <td rowspan='2'>✅</td>
        <td><b>macOS:</b> 14*, 15*, 26*</td>
        <td rowspan='2'>Chromium 159.0.8154.6, Chrome, Firefox 159.0, Webkit 27.2</td>
        <td rowspan='2'>December 16th, 2027</td>
      </tr>
      <tr>
        <td><b>Windows:</b> 10, 11</td>
      </tr>
    </tbody>
    <tbody>
      <tr>
        <td rowspan='2'>1.64.1</td>
        <td rowspan='2'>24</td>
        <td rowspan='2'>✅</td>
        <td><b>macOS:</b> 14*, 15*, 26*</td>
        <td rowspan='2'>Chromium 156.0.8078.4, Chrome, Firefox 157.0, Webkit 27.2</td>
        <td rowspan='2'>November 16th, 2027</td>
      </tr>
      <tr>
        <td><b>Windows:</b> 10, 11</td>
      </tr>
    </tbody>
    <tbody>
      <tr>
        <td rowspan='2'>1.63.0</td>
        <td rowspan='2'>24</td>
        <td rowspan='2'>✅</td>
        <td><b>macOS:</b> 14*, 15*, 26*</td>
        <td rowspan='2'>Chromium 153.0.8010.12, Chrome, Firefox 155.0, Webkit 26.6</td>
        <td rowspan='2'>October 22nd, 2027</td>
      </tr>
      <tr>
        <td><b>Windows:</b> 10, 11</td>
      </tr>
    </tbody>
    <tbody>
      <tr>
        <td rowspan='2'>1.62.1</td>
        <td rowspan='2'>24</td>
        <td rowspan='2'>✅</td>
        <td><b>macOS:</b> 14*, 15*, 26*</td>
        <td rowspan='2'>Chromium 151.0.7922.34, Chrome, Firefox 153.0, Webkit 26.5</td>
        <td rowspan='2'>August 10th, 2027</td>
      </tr>
      <tr>
        <td><b>Windows:</b> 10, 11</td>
      </tr>
    </tbody>
    <tbody>
      <tr>
        <td rowspan='2'>1.61.1</td>
        <td rowspan='2'>24</td>
        <td rowspan='2'>✅</td>
        <td><b>macOS:</b> 14*, 15*, 26*</td>
        <td rowspan='2'>Chromium 149.0.7827.55, Chrome, Firefox 151.0, Webkit 26.5</td>
        <td rowspan='2'>July 9th, 2027</td>
      </tr>
      <tr>
        <td><b>Windows:</b> 10, 11</td>
      </tr>
    </tbody>
    <tbody>
      <tr>
        <td rowspan='2'>1.60.0</td>
        <td rowspan='2'>24</td>
        <td rowspan='2'>✅</td>
        <td><b>macOS:</b> 14*, 15*, 26*</td>
        <td rowspan='2'>Chromium 148.0.7778.96, Chrome, Firefox 150.0.2, Webkit 26.4</td>
        <td rowspan='2'>June 15th, 2027</td>
      </tr>
      <tr>
        <td><b>Windows:</b> 10, 11</td>
      </tr>
    </tbody>
    <tbody>
      <tr>
        <td rowspan='2'>1.58.2</td>
        <td rowspan='2'>22</td>
        <td rowspan='2'>✅</td>
        <td><b>macOS:</b> 14*, 15*</td>
        <td rowspan='2'>Chromium 145.0.7632.6, Chrome, Firefox 146.0.1, Webkit 26.0</td>
        <td rowspan='2'>March 25th, 2027</td>
      </tr>
      <tr>
        <td><b>Windows:</b> 10, 11</td>
      </tr>
    </tbody>
    <tbody>
      <tr>
        <td rowspan='2'>1.58.1</td>
        <td rowspan='2'>22</td>
        <td rowspan='2'>✅</td>
        <td><b>macOS:</b> 14*, 15*</td>
        <td rowspan='2'>Chromium 145.0.7632.6, Chrome, Firefox 146.0.1, Webkit 26.0</td>
        <td rowspan='2'>February 25th, 2027</td>
      </tr>
      <tr>
        <td><b>Windows:</b> 10, 11</td>
      </tr>
    </tbody>
    <tbody>
      <tr>
        <td rowspan='2'>1.57.0</td>
        <td rowspan='2'>22</td>
        <td rowspan='2'>✅</td>
        <td><b>macOS:</b> 12, 13</td>
        <td rowspan='2'>Chromium 143.0.7499.4, Chrome, Firefox 144.0.2, Webkit 26.0</td>
        <td rowspan='2'>January 23rd, 2027</td>
      </tr>
      <tr>
        <td><b>Windows:</b> 10, 11</td>
      </tr>
    </tbody>
    <tbody>
    <tr>
      <td rowspan='2'>1.56.1</td>
      <td rowspan='2'>22</td>
      <td rowspan='2'>✅</td>
      <td><b>macOS:</b> 12, 13</td>
      <td rowspan='2'>Chromium 141.0.7390.37, Chrome, Firefox 142.0.1, Webkit 26.0</td>
      <td rowspan='2'>November 30th, 2026</td>
    </tr>
    <tr>
      <td><b>Windows:</b> 10, 11</td>
    </tr>
  </tbody>
</table>
<!-- vale sauce.DateFormat = YES -->

*macOS 14+ requires an appropriate subscription. For additional details see [macOS Browser Tests on Apple Silicon](/web-apps/macos-apple-silicon)

The **Node.js Version** column shows the Node.js version the Sauce runner is built with. On Sauce Cloud, tests run on Node.js 22.11.0 unless you set [`nodeVersion`](/web-apps/automated-testing/playwright/advanced#using-nodejs-runtime-on-sauce-cloud). To run on Node.js 24, set `nodeVersion: v24`.

The version numbers in the **Supported Browsers** column are the Chromium, Firefox, and WebKit builds bundled with each Playwright release, as published in the [Playwright release notes](https://playwright.dev/docs/release-notes). "Chrome" refers to the stable Google Chrome channel and is not version-pinned to the Playwright release.

## How to Get Started

- [Quickstart](/web-apps/automated-testing/playwright/quickstart): Use our demo repository to quickly set up and run a sample Playwright project and test to see the results.
- [Run your own tests](/web-apps/automated-testing/playwright/yaml): Customize `saucectl` to run your existing tests just by modifying the `config.yml` file for your project.
- [Incorporate `saucectl` in your pipeline](/dev/cli/saucectl/usage/use-cases/#integrating-saucectl-in-your-ci-pipeline): Playwright on Sauce supports CI integrations with Circle CI, GitLab, Jenkins, and GitHub Actions.
- [Native Playwright](/web-apps/automated-testing/playwright/native) (Beta): Run your existing Playwright tests on Sauce Labs browsers from your own machine or CI, with no code changes.
- [Playwright SDK](/web-apps/automated-testing/playwright/sdk) (Beta): Run your tests on Sauce Labs with no code changes, and see each test's status, retries, and video. Available for Python; more languages coming soon.

## Playwright Reporter for Sauce Labs

If you prefer to stay in Playwright, try the [Playwright Sauce Labs Reporter](https://github.com/saucelabs/sauce-playwright-reporter). Connect to your Sauce Labs account from within your Playwright project to configure and run your tests directly from Playwright.

## Limitations

Please check the [Limitations Page](playwright/limitations.md).
