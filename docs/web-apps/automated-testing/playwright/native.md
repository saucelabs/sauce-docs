---
id: native
title: Native Playwright on Sauce Labs
sidebar_label: Native Playwright
description: Run your existing Playwright tests on Sauce Labs browsers from your own machine or CI, with no changes to your test code.
keywords:
- playwright
- native-playwright
- playwright-sdk
- browsertype-connect
- playwright-python
- web-testing
---

import useBaseUrl from '@docusaurus/useBaseUrl';

<p><span className="sauceGreen">Beta</span></p>

Native Playwright runs your existing Playwright tests on Sauce Labs browsers, from your own machine or CI pipeline,
with no changes to your test code. You keep the test runner, reporters, and traces you already use, and get
Chromium, Firefox, and WebKit on Linux and Windows 11, with a video of every browser in Sauce Labs. With the
Playwright SDK, each test also appears in Sauce Labs with its own status, retry attempts, and video.

:::note Beta
Native Playwright is in Beta. Features, supported versions, and how results appear in Sauce Labs may change
before general availability. Tell your Sauce Labs Customer Success Manager or Solutions Engineer what works and
what doesn't for your suite.
:::

## What You'll Need

- A Sauce Labs account ([Log in](https://accounts.saucelabs.com/am/XUI/#login/) or sign up for a
  [free trial license](https://saucelabs.com/sign-up)).
- Your Sauce Labs [username and access key](https://app.saucelabs.com/user-settings), set as the
  `SAUCE_USERNAME` and `SAUCE_ACCESS_KEY` environment variables.
- Playwright 1.59 to 1.65 in your project (see [Supported Platforms](#supported-platforms)).
- Virtual device concurrency in the US West or EU Central data center.

## How to Get Started

The Playwright SDK for your language is the recommended way to run on Native Playwright. It connects your tests to
Sauce Labs for you, with no code changes, and reports each test's results.

| Your tests are written in | How to start |
| :--- | :--- |
| Python, with pytest and pytest-playwright | Install the [Playwright SDK](/web-apps/automated-testing/playwright/sdk). Your tests run on Sauce Labs with no code changes, and each test is listed in Sauce Labs with its status, retries, and video. |
| JavaScript or TypeScript, with Playwright Test | Install the [Playwright SDK](/web-apps/automated-testing/playwright/sdk). Your tests run on Sauce Labs with no code changes, and each test is listed in Sauce Labs with its status, retries, and video. |
| Java | SDK coming soon. Until then, [connect directly](#connect-directly). See the [Java example project](https://github.com/saucelabs-training/demo-java/tree/main/playwright-examples). |
| .NET | SDK coming soon. Until then, [connect directly](#connect-directly). See the [.NET example project](https://github.com/saucelabs-training/demo-csharp/tree/main/PlaywrightExamples). |

## Supported Platforms

| Item | Supported during the Beta |
| :--- | :--- |
| Data centers | US West 1 (`us-west-1`), EU Central 1 (`eu-central-1`) |
| Operating systems | Linux, Windows 11 |
| Browsers | The Chromium, Firefox, and WebKit builds bundled with your Playwright version |
| Playwright versions | 1.59, 1.60, 1.61, 1.62, 1.63, 1.64, 1.65 |

The browser versions follow the Playwright release you run, as listed in the
[Playwright release notes](https://playwright.dev/docs/release-notes). Use the same major and minor Playwright
version on your side as you request from Sauce Labs. If you request a version Sauce Labs doesn't support, the
response lists the versions that are available.

## Connect Directly

:::note
SDKs for Java and .NET are coming soon, and will be the recommended way to run those tests on Sauce Labs. Until
they're available, connect directly as this section describes. If you write your tests in JavaScript, TypeScript, or
Python, use the [Playwright SDK](/web-apps/automated-testing/playwright/sdk) instead.
:::

To connect directly, you request a browser from Sauce Labs, then pass the `wsEndpoint` you get back to
Playwright's `connect()`. Each browser you request is one Sauce Labs job.

### Request a Browser

Send a `POST` request to the session endpoint for your data center, authenticated with your username and access
key:

| Data center | Session endpoint |
| :--- | :--- |
| US West 1 | `https://ondemand.us-west-1.saucelabs.com/playwright/session` |
| EU Central 1 | `https://ondemand.eu-central-1.saucelabs.com/playwright/session` |

```json title="Request body"
{
  "browserName": "chromium",
  "platformName": "Linux",
  "playwrightVersion": "1.65",
  "sauce:options": {
    "name": "checkout-chromium-worker-0",
    "build": "checkout-e2e-12345"
  }
}
```

| Field | Description |
| :--- | :--- |
| `browserName` | `chromium`, `firefox`, or `webkit`. |
| `platformName` | `Linux` or `Windows 11`. |
| `playwrightVersion` | The major and minor version of your Playwright client, such as `1.65`. |
| `sauce:options.name` | The job name shown in Sauce Labs. See [Test name characters](#name-and-group-your-jobs). |
| `sauce:options.build` | The build to group the job in. Use the same value for every job in a CI run. |
| `sauce:options.tunnelName` | Optional. The name of a running [Sauce Connect tunnel](#test-apps-behind-your-firewall). |
| `sauce:options.tunnelOwner` | Optional. The username of the tunnel owner, if another user started the tunnel. |
| `sauce:options.idleTimeout` | Optional. How many seconds the browser waits for a new command before the job times out. The default is 90 and the maximum is 1000. Raise it if you stop at breakpoints while debugging. See [`idleTimeout`](/dev/test-configuration-options#idletimeout). |

While Sauce Labs prepares the browser, or waits for a free concurrency slot, it answers `303 See Other`. Follow
the `Location` header with a `GET` request, using the same credentials, until you get `200 OK`:

```json title="Response"
{
  "value": {
    "sessionId": "1f2e3d4c5b6a47988766554433221100",
    "wsEndpoint": "wss://..."
  }
}
```

`sessionId` is the Sauce Labs job ID. Pass `wsEndpoint` to Playwright's `connect()`. When you close the
browser, the job ends.

:::caution
Some HTTP clients stop following redirects after a small number of hops. If your account is at its concurrency
limit, Sauce Labs can answer with many `303` responses before a browser is free, so follow them in a loop of your
own, as the examples below do.
:::

### Connect Playwright

In Playwright Test, set `connectOptions` to a function. Playwright runs it once per worker, so each worker gets
its own Sauce Labs browser. Keep your existing `playwright.config.ts` for local runs and add a Sauce Labs config
that extends it:

```ts title="sauce-session.ts"
const ONDEMAND = 'https://ondemand.us-west-1.saucelabs.com';
const auth = 'Basic ' + Buffer.from(
  `${process.env.SAUCE_USERNAME}:${process.env.SAUCE_ACCESS_KEY}`,
).toString('base64');

export async function createSauceSession(browserName: string, name: string) {
  const headers = { Authorization: auth, 'Content-Type': 'application/json' };
  let res = await fetch(`${ONDEMAND}/playwright/session`, {
    method: 'POST',
    headers,
    redirect: 'manual',
    body: JSON.stringify({
      browserName,
      platformName: 'Linux',
      playwrightVersion: '1.65', // match @playwright/test in package.json
      'sauce:options': { name, build: process.env.SAUCE_BUILD_NAME },
    }),
  });
  // 303: Sauce Labs is still preparing the browser or waiting for a free slot
  while (res.status === 303) {
    const location = new URL(res.headers.get('location')!, ONDEMAND);
    res = await fetch(location, { headers, redirect: 'manual' });
  }
  if (res.status !== 200) {
    throw new Error(`Sauce Labs session failed (HTTP ${res.status}): ${await res.text()}`);
  }
  const { value } = await res.json();
  return { jobId: value.sessionId as string, wsEndpoint: value.wsEndpoint as string };
}
```

```ts title="playwright.sauce.config.ts"
import { defineConfig } from '@playwright/test';
import config from './playwright.config';
import { createSauceSession } from './sauce-session';

export default defineConfig(config, {
  use: {
    connectOptions: (async ({}, use, workerInfo) => {
      const browserName = workerInfo.project.use.browserName ?? 'chromium';
      const name = `${workerInfo.project.name}-worker-${workerInfo.workerIndex}`;
      const { wsEndpoint } = await createSauceSession(browserName, name);
      await use({ wsEndpoint, timeout: 120_000 });
    }) as any,
  },
});
```

```bash
export SAUCE_BUILD_NAME="checkout-e2e-$CI_PIPELINE_ID"
npx playwright test --config playwright.sauce.config.ts
```

Playwright for Java and .NET connect the same way: request a browser, then pass `wsEndpoint` to
`BrowserType.connect()`. For complete, runnable projects, see the example projects for
[JavaScript](https://github.com/saucelabs-training/demo-js/tree/main/playwright),
[Java](https://github.com/saucelabs-training/demo-java/tree/main/playwright-examples), and
[.NET](https://github.com/saucelabs-training/demo-csharp/tree/main/PlaywrightExamples).

### Recommended Playwright Test Settings

| Setting | Recommended value | Why |
| :--- | :--- | :--- |
| `workers` | At most your Sauce Labs concurrency | Each worker holds one Sauce Labs browser. |
| `retries` | `process.env.CI ? 1 : 0` | Playwright runs a retry in a new worker, so each retry is a new Sauce Labs job. |
| `trace` | `retain-on-failure` | Traces stay in your local `test-results/` folder, as they do today. |
| `projects` | One per browser engine | Each project's workers are separate jobs. |
| `channel` | Leave it unset | Branded Chrome and Edge aren't available on Native Playwright. |

:::tip
Playwright starts a new worker after a test fails, and each new worker requests a new Sauce Labs browser. A run
with failures therefore has more jobs than `workers`, and briefly uses an extra concurrency slot while the old
browser shuts down.
:::

## Name and Group Your Jobs

- **Build:** set `sauce:options.build` to the same value, such as your CI pipeline ID, for every job in a run.
  Sauce Labs groups them in one build.
- **Job name:** job names can contain letters, digits, dashes (`-`), and underscores (`_`). Spaces and common
  punctuation are replaced with dashes. A name with non-ASCII characters, such as `·` or `é`, is rejected and the
  browser isn't started. See [Special Characters in Test Names](/web-apps/automated-testing/playwright/limitations#special-characters-in-test-names).

## Test Apps Behind Your Firewall

To test an app that Sauce Labs can't reach over the internet, start a
[Sauce Connect Proxy](/secure-connections/sauce-connect-5) tunnel and pass its name in
`sauce:options.tunnelName`.

- **Wait for the tunnel to be ready.** Request browsers only after Sauce Connect reports that you may start your
  tests. A request sent before that can fail with `No active tunnel found`.
- **Testing `localhost`:** Sauce Connect 5 blocks requests to `localhost` by default. Start the tunnel with
  `--proxy-localhost` set to `allow` or `direct`. See
  [Proxying Localhost with Sauce Connect 5](/secure-connections/sauce-connect-5/guides/localhost-proxying).

## Mobile Web Testing with Device Emulation

Playwright's [device emulation](https://playwright.dev/docs/emulation) works on Native Playwright. Profiles such as
`Pixel 7` or `iPhone 15` set the viewport, user agent, and touch support on a desktop Chromium, Firefox, or WebKit
browser, and each context's video is recorded at the emulated viewport size.

Emulation checks your responsive layout. It doesn't run a mobile browser: for Chrome on Android or Safari on iOS,
use [Android emulators and iOS simulators](/mobile-apps/automated-testing/appium/virtual-devices) or
[real devices](/mobile-apps/supported-devices).

## View Your Results

During the Beta, the **Test Results** and **Build Details** pages list Native Playwright runs by job, not by test.
Each job is one browser opened by one worker of your test runner. For example, a run with 4 workers on 2 browsers
shows as 8 jobs in one build.

<img src={useBaseUrl('img/playwright/native-build-details.png')} alt="Build Details page for a Native Playwright run, listing eight jobs: four workers on Firefox and four on Chromium"/>

What you see when you open a job depends on whether you use the SDK.

### With the Playwright SDK

Select a job to open the **Test Details** page. It shows the tests that ran in that job, one at a time, with each
test's name, file, status, retry attempts, video, and steps.

<img src={useBaseUrl('img/playwright/native-test-details.png')} alt="Test Details page for a flaky test, with the attempt picker open showing a failed first attempt and a passed second attempt, the test's steps (page load, fills, click, assertion), and the video paused at the selected click step"/>

To see every test in the run, across all its jobs and browsers, select **All tests**. The list groups tests by file,
and you can search or filter by status, then select a test to open it.

<img src={useBaseUrl('img/playwright/native-all-tests.png')} alt="All Tests list grouped by file, showing passed, failed, and flaky tests with their browser and duration"/>

For more, see
[Playwright SDK: View Your Results](/web-apps/automated-testing/playwright/sdk#view-your-results).

### Without an SDK

Select a job to see:

- a video for each browser context, listed by number (`context-1`, `context-2`)
- the job's commands and logs

The job doesn't list the tests that ran in it, and shows **Complete** with no pass or fail. Per-test results for
Java and .NET come with their SDKs, which are coming soon.

## Limitations

These apply to Native Playwright during the Beta:

| Area | Limitation | Workaround |
| :--- | :--- | :--- |
| Operating systems | Linux and Windows 11 only. macOS and Windows 10 aren't available. | Use [`saucectl`](/web-apps/automated-testing/playwright) for macOS. |
| Data centers | US West 1 and EU Central 1 only. | — |
| Branded browsers | Only Playwright's Chromium, Firefox, and WebKit. Setting `channel` to `chrome` or `msedge` doesn't give you branded Chrome or Edge. | Use `saucectl` or [Playwright over Selenium Grid](/web-apps/automated-testing/playwright/selenium-grid). |
| Test results without an SDK | Sauce Labs doesn't know which tests ran in a job, and jobs show **Complete** with no pass or fail. | For JavaScript, TypeScript, and Python, use the [Playwright SDK](/web-apps/automated-testing/playwright/sdk). SDKs for Java and .NET are coming soon. |
| Command names | Commands are listed by Playwright's internal names, such as `Frame.click` and `Frame.fill`, not by the step titles in your Playwright report. | Expand a command to see its selector and value. |
| Live view | You can't watch the browser while a job runs. The job page shows the video after the job ends. `page.pause()` doesn't open the Playwright Inspector. | To watch the browser live while you debug, use [Playwright over Selenium Grid](/web-apps/automated-testing/playwright/selenium-grid) and run your tests headed. |
| Typed values | A `Frame.fill` command shows the text it typed in plain text, including passwords, to anyone who can view the job. | Use test-only credentials in tests that run on Sauce Labs. |

## Frequently Asked Questions

### How is Native Playwright different from `saucectl` and Playwright over Selenium Grid?

Sauce Labs offers three ways to run Playwright tests:

| | Native Playwright (Beta) | `saucectl` | Playwright over Selenium Grid |
| :--- | :--- | :--- | :--- |
| Where your tests run | Your machine or CI | A Sauce Labs VM | Your machine or CI |
| Browsers | Chromium, Firefox, WebKit | Chromium, Chrome, Firefox, WebKit | Chrome, Edge |
| Languages | Any Playwright language | JavaScript, TypeScript | Any Playwright language |
| Operating systems | Linux, Windows 11 | Windows, macOS | Windows, macOS, Linux (Chrome only), ChromiumOS |
| Per-test results in Sauce Labs | JavaScript, TypeScript, and Python, with the [Playwright SDK](/web-apps/automated-testing/playwright/sdk). Java and .NET coming soon. | No | No |

Choose Native Playwright when you want to keep running your suite from your own machine or CI, with the runner,
reporters, and traces you already use.

## More Information

- [Playwright SDK](/web-apps/automated-testing/playwright/sdk)
- [Playwright: Connecting to a remote browser](https://playwright.dev/docs/api/class-browsertype#browser-type-connect)
- [Data Center Endpoints](/basics/data-center-endpoints)
