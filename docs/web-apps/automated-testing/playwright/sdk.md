---
id: sdk
title: Playwright SDK
sidebar_label: Playwright SDK
description: Run your Playwright tests on Sauce Labs browsers with the Sauce Labs Playwright SDK, with per-test status, retries, and video in Sauce Labs. Available for JavaScript, TypeScript, and Python during the Beta.
keywords:
- playwright
- playwright-test
- javascript
- typescript
- python
- pytest-playwright
- native-playwright
- sdk
---

import useBaseUrl from '@docusaurus/useBaseUrl';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<p><span className="sauceGreen">Beta</span></p>

The Sauce Labs Playwright SDK runs your existing Playwright tests on Sauce Labs browsers. You install one package and
set your credentials, and your tests run on Chromium, Firefox, or WebKit on Sauce Labs with no change to your test
code. Every test then appears in Sauce Labs with its name, status, retry attempts, and its own video.

During the Beta, the SDK is available for JavaScript and TypeScript, with Playwright Test, and for Python, with pytest
and `pytest-playwright`. SDKs for Java and .NET are coming soon.

:::note Beta
The SDK and [Native Playwright](/web-apps/automated-testing/playwright/native) are in Beta. Settings and how
results appear in Sauce Labs may change before general availability.
:::

## What You'll Need

- A Sauce Labs account ([Log in](https://accounts.saucelabs.com/am/XUI/#login/) or sign up for a
  [free trial license](https://saucelabs.com/sign-up)), with virtual device concurrency in US West 1 or EU Central 1.
- Your Sauce Labs [username and access key](https://app.saucelabs.com/user-settings).
- Playwright 1.59 to 1.65, the versions Native Playwright supports.

<Tabs groupId="sdk-lang">
<TabItem value="js" label="JavaScript/TypeScript" default>

- Node.js 18.19 or later.
- A test suite that runs with [Playwright Test](https://playwright.dev/docs/intro) (`@playwright/test`).
- npm, pnpm, or Yarn. With Yarn, use the `node-modules` linker. See [Limitations](#limitations).

</TabItem>
<TabItem value="python" label="Python">

- Python 3.12 or later.
- A test suite that uses [pytest-playwright](https://playwright.dev/python/docs/test-runners) 0.10 or later,
  with pytest 8 or later.

</TabItem>
</Tabs>

## Install the SDK

<Tabs groupId="sdk-lang">
<TabItem value="js" label="JavaScript/TypeScript" default>

The SDK is published on npm as [`@saucelabs/playwright`](https://www.npmjs.com/package/@saucelabs/playwright).
Install it in your Playwright Test project:

```bash
npm install --save-dev @saucelabs/playwright
```

npm doesn't install the SDK next to a Playwright Test version older than 1.59.

Installing the SDK changes nothing on its own. It runs only when you load it on the test command, as described in
[Run Your Tests](#run-your-tests).

</TabItem>
<TabItem value="python" label="Python">

The SDK is published on PyPI as [`saucelabs-playwright`](https://pypi.org/project/saucelabs-playwright/). Install
it in the virtual environment you run your tests from:

```bash
pip install saucelabs-playwright "playwright>=1.59,<1.66"
```

The `playwright` version range keeps your client at a version Native Playwright supports.

The SDK is a pytest plugin. Once it's installed, it's on for every pytest run in that environment that uses
pytest-playwright. To run the same tests on local browsers, turn it off with `SAUCE_PW_SDK_DISABLED=1`, or keep the
SDK in a separate virtual environment.

</TabItem>
</Tabs>

### Stay Up to Date During the Beta

We release fixes to the SDK often during the Beta.

<Tabs groupId="sdk-lang">
<TabItem value="js" label="JavaScript/TypeScript" default>

To update to the latest release, run:

```bash
npm install --save-dev @saucelabs/playwright@latest
```

Beta releases are numbered as pre-releases of 1.0.0, such as `1.0.0-beta.1`.

</TabItem>
<TabItem value="python" label="Python">

A new environment, such as a fresh CI runner, installs the latest release automatically. To update an environment
you reuse, run:

```bash
pip install --upgrade saucelabs-playwright
```

If you list the SDK in a requirements file, leave it without a version. Beta releases are numbered as pre-releases
of 1.0.0, such as `1.0.0b1`, so a specifier like `saucelabs-playwright>=1.0` matches none of them and the install
fails.

</TabItem>
</Tabs>

## Run Your Tests

<Tabs groupId="sdk-lang">
<TabItem value="js" label="JavaScript/TypeScript" default>

1. Set your credentials and a build name:

   ```bash
   export SAUCE_USERNAME="your-username"
   export SAUCE_ACCESS_KEY="your-access-key"
   export SAUCE_BUILD_NAME="checkout-e2e-$CI_PIPELINE_ID"
   ```

2. Load the SDK through `NODE_OPTIONS` on the test command:

   ```bash
   NODE_OPTIONS="--require @saucelabs/playwright/register" npx playwright test
   ```

3. Open [Test Results](https://app.saucelabs.com/dashboard/tests/vdc) in Sauce Labs. Each job opens on its tests.

Set `NODE_OPTIONS` on the test command only, not for the whole CI job. Every Node.js program reads it, so a step
such as `npm ci` fails if it runs before the SDK is installed. If `NODE_OPTIONS` already holds options, add this one
to them.

Your local Playwright output, reports, and exit code are the same as when you run locally. The SDK prints nothing
when all goes well. In Playwright's HTML report, each test that ran on Sauce Labs has a **Sauce Labs job**
annotation with its job ID.

:::tip VS Code
To run tests on Sauce Labs from the Playwright extension for VS Code, add `NODE_OPTIONS` to the extension's
`playwright.env` setting, and start VS Code with `SAUCE_USERNAME` and `SAUCE_ACCESS_KEY` in its environment.
:::

</TabItem>
<TabItem value="python" label="Python">

1. Set your credentials and a build name:

   ```bash
   export SAUCE_USERNAME="your-username"
   export SAUCE_ACCESS_KEY="your-access-key"
   export SAUCE_BUILD_NAME="checkout-e2e-$CI_PIPELINE_ID"
   ```

2. Run pytest as usual:

   ```bash
   pytest --browser chromium --browser firefox --tracing retain-on-failure
   ```

3. Open [Test Results](https://app.saucelabs.com/dashboard/tests/vdc) in Sauce Labs. Each job opens on its tests.

Your local pytest output, reports, and exit code are the same as when you run locally.

</TabItem>
</Tabs>

## Configure the SDK

The SDK reads its settings from environment variables. Set them in the environment of the test command: a
`playwright.config.ts` or `conftest.py` that loads them, as dotenv does, sets them too late.

| Environment variable | Default | Description |
| :--- | :--- | :--- |
| `SAUCE_USERNAME` | — | Required. Your Sauce Labs username. |
| `SAUCE_ACCESS_KEY` | — | Required. Your Sauce Labs access key. |
| `SAUCE_REGION` | `us-west-1` | The data center to run in: `us-west-1` or `eu-central-1`. The short names `us-west` and `eu-central` also work. |
| `SAUCE_BUILD_NAME` | Generated once per run | The build that groups all jobs of a run. Set it to your CI pipeline or run ID. |
| `SAUCE_PW_SDK_PLATFORM_NAME` | `Linux` | The operating system: `Linux` or `Windows 11`. |
| `SAUCE_TUNNEL_NAME` | Not set | The name of a running [Sauce Connect tunnel](#test-apps-behind-your-firewall). |
| `SAUCE_TUNNEL_OWNER` | Not set | The username of the tunnel owner, if another user started the tunnel. Used only with `SAUCE_TUNNEL_NAME`. |
| `SAUCE_PW_SDK_DISABLED` | Not set | Set to `1`, `true`, or `yes` to turn the SDK off and use local browsers. |
| `DEBUG` | Not set | JavaScript and TypeScript only. Set to `saucelabs:playwright` to print the SDK's debug messages. |

The test runner options you already use work the same way on Sauce Labs:

<Tabs groupId="sdk-lang">
<TabItem value="js" label="JavaScript/TypeScript" default>

| Playwright Test option | On Sauce Labs |
| :--- | :--- |
| `projects` with `browserName` `chromium`, `firefox`, or `webkit` | Each project's tests run in their own Sauce Labs jobs. |
| `use: { ...devices['Pixel 7'] }` | Emulates the device on a desktop browser. See [Mobile web testing](/web-apps/automated-testing/playwright/native#mobile-web-testing-with-device-emulation). |
| `workers` | Each worker holds one Sauce Labs browser. See [Run Tests in Parallel](#run-tests-in-parallel). |
| `retries` | Each retry runs in a new Sauce Labs job. See [Retries and Flaky Tests](#retries-and-flaky-tests). |
| `use: { trace: 'retain-on-failure' }` or `'on'` | Uploads the traces Playwright keeps to Sauce Labs. See [Traces](#traces). |
| `launchOptions` | `args`, `channel`, `chromiumSandbox`, `firefoxUserPrefs`, `headless`, `ignoreDefaultArgs`, `proxy`, and `timeout` are sent to the Sauce Labs browser. Other launch options apply only on your machine. |
| `connectOptions` | Ignored, since every browser runs on Sauce Labs. The SDK warns once. |

</TabItem>
<TabItem value="python" label="Python">

| pytest-playwright option | On Sauce Labs |
| :--- | :--- |
| `--browser chromium`, `firefox`, `webkit` | Each browser runs in its own Sauce Labs job. Repeat the option to run several. |
| `--device "Pixel 7"` | Emulates the device on a desktop browser. See [Mobile web testing](/web-apps/automated-testing/playwright/native#mobile-web-testing-with-device-emulation). |
| `--tracing retain-on-failure` or `on` | Uploads the traces pytest-playwright keeps to Sauce Labs. See [Traces](#traces). |
| Browser launch options | `args`, `channel`, `chromium_sandbox`, `firefox_user_prefs`, `headless`, `ignore_default_args`, `proxy`, and `timeout` apply to the Sauce Labs browser. Other launch options apply only on your machine. |

</TabItem>
</Tabs>

Don't set `channel` to `chrome` or `msedge`. Branded Chrome and Edge aren't available on Native Playwright: on Linux,
Sauce Labs rejects the browser request, and on Windows 11 the test runs in Playwright's Chromium.

### Run Tests in Parallel

<Tabs groupId="sdk-lang">
<TabItem value="js" label="JavaScript/TypeScript" default>

Each Playwright Test worker runs its tests in one Sauce Labs job, and holds one Sauce Labs browser while it runs.
Keep `workers` at or below your Sauce Labs concurrency.

Playwright starts a new worker after a test fails, and when a worker moves to another project, so a run has more
jobs than `workers`. All jobs of a run share one build. Each shard of a sharded run is a run of its own, so set
`SAUCE_BUILD_NAME` to the same value in every shard to keep them in one build.

If your account is at its concurrency limit, a test waits up to about five minutes for a browser, then fails.

</TabItem>
<TabItem value="python" label="Python">

Use [pytest-xdist](https://pypi.org/project/pytest-xdist/) to run tests in parallel:

```bash
pytest -n 4 --browser chromium --browser webkit
```

Each pytest worker runs its tests in one Sauce Labs job per browser, so this run uses up to 8 concurrency slots
and creates 8 jobs, all in one build. Keep workers × browsers at or below your Sauce Labs concurrency. If your
account is at its limit, the SDK waits for a free slot.

:::tip Keep a file's tests together
By default, pytest-xdist sends tests to whichever worker is free, so the tests of one file can end up in different
jobs. Add `--dist loadfile` to run each file's tests on the same worker, and so in the same job.
:::

</TabItem>
</Tabs>

### Retries and Flaky Tests

<Tabs groupId="sdk-lang">
<TabItem value="js" label="JavaScript/TypeScript" default>

Set `retries` in `playwright.config.ts`, such as `retries: process.env.CI ? 1 : 0`. Playwright runs each retry in a
new worker, so in a new Sauce Labs job with a new browser. Sauce Labs lists every attempt under the same test, and a
test that passes on a retry shows as **Flaky**. The failed attempt's job shows as **Failed**.

</TabItem>
<TabItem value="python" label="Python">

Use [pytest-rerunfailures](https://pypi.org/project/pytest-rerunfailures/) to retry failed tests, with
`--reruns 1` or `@pytest.mark.flaky(reruns=1)`. Each rerun is listed as an attempt of the same test in Sauce Labs,
and a test that passes on a rerun shows as **Flaky**.

</TabItem>
</Tabs>

### Traces

The SDK uploads each browser trace that Playwright keeps, up to 100 MiB each, to the test's job.

<Tabs groupId="sdk-lang">
<TabItem value="js" label="JavaScript/TypeScript" default>

Turn tracing on with Playwright's `trace` option, such as `use: { trace: 'retain-on-failure' }`. Before uploading,
the SDK removes what API request contexts record (the `request` fixture and `request.newContext()`), and the data,
headers, and query of each API call in your test's own steps. Up to Playwright 1.62, calls made with a page's
`context.request` are part of the browser's trace, so they're uploaded with it.

In Playwright's HTML report, a test whose trace was uploaded has a **Sauce Labs trace** annotation with the trace's
name in its job.

</TabItem>
<TabItem value="python" label="Python">

Turn tracing on with `--tracing retain-on-failure` or `--tracing on`. Traces of API request contexts stay on your
machine.

</TabItem>
</Tabs>

:::caution
Playwright traces contain each request's headers and cookies, your test source code, and the files your tests
attach, so they can contain secrets. Only enable tracing on Sauce Labs if that's acceptable for your account.
:::

During the Beta, Sauce Labs doesn't open traces from the test page yet. Download them from the job's assets with
the [Jobs API](/dev/api/jobs#list-job-assets) and open them in [Playwright Trace Viewer](https://trace.playwright.dev).

### Test Apps Behind Your Firewall

Start a [Sauce Connect Proxy](/secure-connections/sauce-connect-5) tunnel, wait until it reports that you may
start your tests, and set `SAUCE_TUNNEL_NAME` to its name. To test `localhost`, see
[Native Playwright: Test Apps Behind Your Firewall](/web-apps/automated-testing/playwright/native#test-apps-behind-your-firewall).

### Run Tests Locally

Set `SAUCE_PW_SDK_DISABLED=1` to run the same suite on local browsers, without creating Sauce Labs jobs:

<Tabs groupId="sdk-lang">
<TabItem value="js" label="JavaScript/TypeScript" default>

```bash
SAUCE_PW_SDK_DISABLED=1 NODE_OPTIONS="--require @saucelabs/playwright/register" npx playwright test
```

Or leave `--require @saucelabs/playwright/register` out of `NODE_OPTIONS`.

</TabItem>
<TabItem value="python" label="Python">

```bash
SAUCE_PW_SDK_DISABLED=1 pytest
```

</TabItem>
</Tabs>

## Write Tests That Report Well

<Tabs groupId="sdk-lang">
<TabItem value="js" label="JavaScript/TypeScript" default>

Tests that use Playwright Test's `page`, `context`, or `browser` fixture run on Sauce Labs and need no changes:

```ts title="checkout.spec.ts"
import { expect, test } from '@playwright/test';

test('shows the inventory', async ({ page }) => {
  await page.goto('https://www.saucedemo.com');
  await expect(page).toHaveTitle('Swag Labs');
});
```

- A test that uses none of these fixtures, such as an API test with the `request` fixture, sends nothing to
  Sauce Labs. A run of only such tests shows nothing there.
- A browser that a test launches itself, as with `chromium.launch()`, runs on your machine, and the SDK warns once.
- A test that only uses a page opened in a `beforeAll` hook or a worker fixture counts toward its job's result, but
  Sauce Labs doesn't know its name.

</TabItem>
<TabItem value="python" label="Python">

The SDK reports each test through its browser context. Tests that use pytest-playwright's `page` or `context`
fixtures need no changes.

If a test creates its own browser context, create it in a fixture that closes it after the test. A test that
closes its own context in the test body shows as **Errored** in Sauce Labs, even when it passed.

```python title="conftest.py"
import pytest


@pytest.fixture
def mobile_page(browser, base_url):
    context = browser.new_context(viewport={"width": 390, "height": 844}, base_url=base_url)
    yield context.new_page()
    context.close()
```

```python title="test_checkout.py"
def test_checkout_on_small_screen(mobile_page):
    mobile_page.goto("/inventory.html")
    ...
```

</TabItem>
</Tabs>

## View Your Results

Sauce Labs organizes an SDK run like this:

**Build** (one per run) → **jobs** (one per test runner worker per browser) → **tests**, grouped by file →
**attempts** (retries)

### Test Results and Build Details

During the Beta, the **Test Results** and **Build Details** pages list jobs, not individual tests. For example, a
pytest run with 4 workers on 2 browsers shows as 8 jobs in one build. Each job is **Passed** or **Failed**.

A job is **Failed** if any test in it didn't end as expected. This includes the failed first attempt of a Flaky test.
A test expected to fail, marked `xfail` in pytest or `test.fail()` in Playwright Test, counts as passed when it fails
as expected. In Playwright Test, a `test.fail()` test that passes makes its job **Failed**.

### Test Details

Open a job to see its tests. The page opens on a test, starting with the first failed test if there is one. For
each test you see:

- its name, file, and status: **Passed**, **Failed**, **Flaky**, **Skipped**, or **Errored**
- the operating system, browser, and duration
- **Attempt N of M** when the test was retried, with a picker to switch between attempts
- the attempt's own video, test steps, and logs

<img src={useBaseUrl('img/playwright/native-test-details.png')} alt="Test Details page for a flaky test, with the attempt picker open showing a failed first attempt and a passed second attempt, the test's steps (page load, fills, click, assertion), and the video paused at the selected click step"/>

**Errored** means Sauce Labs received no result for the test. See [Write Tests That Report Well](#write-tests-that-report-well).

### All Tests

Select **All tests** to list every test in the run, across all its jobs and browsers, grouped by file. Search or
filter by status, then select a test to open it.

<img src={useBaseUrl('img/playwright/native-all-tests.png')} alt="All Tests list grouped by file, showing passed, failed, and flaky tests with their browser and duration"/>

## What the SDK Sends to Sauce Labs

Your browsers run on Sauce Labs, so the pages your tests open, and the Playwright commands your tests send, go
through Sauce Labs. Sauce Labs records those commands as each test's steps, with the selector and any text typed with
`fill`. The SDK also sends:

- the file path, name, line number, retry number, and result of each test that uses a browser
- the build name, a run ID, the number of workers, and the versions of your language runtime, test runner,
  Playwright, and the SDK
- the browser, the platform, and the launch options that apply on Sauce Labs, including `proxy` with its
  username and password
- the traces Playwright keeps, if you turn tracing on

:::caution
Test steps show the text your tests type with `fill`, including passwords, and traces contain request headers,
cookies, and your test source code. Use test-only credentials in tests you run on Sauce Labs.
:::

## Troubleshooting

<Tabs groupId="sdk-lang">
<TabItem value="js" label="JavaScript/TypeScript" default>

The SDK's messages start with `Sauce Playwright SDK:`. A problem in the SDK itself never fails a test or changes the
run's exit code. For more detail, set `DEBUG=saucelabs:playwright`.

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| The run stops before any test with "set SAUCE_USERNAME and SAUCE_ACCESS_KEY", though your config loads them | The SDK reads its settings when the test command starts, before `playwright.config.ts` runs | Set the variables in the environment of the test command. |
| Browser tests fail at once with a message about your credentials | Sauce Labs rejected the credentials | Check `SAUCE_USERNAME`, `SAUCE_ACCESS_KEY`, and `SAUCE_REGION`. To run locally, set `SAUCE_PW_SDK_DISABLED=1`. |
| `npm ci` or another tool fails to find `@saucelabs/playwright/register` | `NODE_OPTIONS` is set for more than the test command | Set `NODE_OPTIONS` on the test command only. |
| Every program fails to start with Yarn | Yarn's Plug'n'Play has no `node_modules` folder, so Node.js can't find the SDK | Set `nodeLinker: node-modules` in `.yarnrc.yml`. |
| Tests still run on local browsers | `NODE_OPTIONS` doesn't reach the test command, or the tests don't use a browser fixture | Check `NODE_OPTIONS` (in VS Code, the `playwright.env` setting), and that tests use `page`, `context`, or `browser`. |
| Tests fail with "no Sauce Labs browser within 300 s" | No free concurrency slot for five minutes | Lower `workers`, or run when fewer of your team's sessions are in use. |
| Tests fail with "Playwright … is not installed on this image" | Sauce Labs doesn't run your Playwright version | Install Playwright Test 1.59 to 1.65. The message lists the supported versions. |
| Tests fail with "launchOptions.channel is only supported on Windows 11" | `channel` is set and the platform is Linux | Remove `channel`. Branded Chrome and Edge aren't available on Native Playwright. |
| Your Playwright report or trace shows `page.evaluate` steps you didn't write | On some Playwright versions the SDK can't hide the calls that tell Sauce Labs which test is running | Nothing to fix. The SDK warns once. |

</TabItem>
<TabItem value="python" label="Python">

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| The run stops before any test, with exit code 4 and a message about `SAUCE_USERNAME` or `SAUCE_ACCESS_KEY` | Credentials are missing, or Sauce Labs rejected them | Check both variables and `SAUCE_REGION`. To run locally, set `SAUCE_PW_SDK_DISABLED=1`. |
| The run stops with `Unknown SAUCE_REGION` | The region name isn't recognized | Use `us-west-1` or `eu-central-1`. |
| Tests error with `Unsupported OS/browser/version/device combo` | `SAUCE_PW_SDK_PLATFORM_NAME` isn't a platform Native Playwright offers | Use `Linux` or `Windows 11`. |
| Tests error with `Unsupported Playwright version` | Your installed Playwright version isn't supported | Install Playwright 1.59 to 1.65. The message lists the supported versions. |
| Tests wait a long time before starting | No free concurrency slot | Lower the number of workers or browsers. |
| A test shows **Errored** but passed locally | The test closed a browser context it created itself | [Create extra contexts in a fixture](#write-tests-that-report-well). |
| pytest prints a **Sauce Labs** warning at the end of the run | The SDK couldn't send a job's status or a trace in time | Your test results are unaffected. Check the network path to Sauce Labs. |
| Your local runs now go to Sauce Labs | The SDK is on for every pytest-playwright run in its environment | Set `SAUCE_PW_SDK_DISABLED=1`, or use a separate virtual environment. |

</TabItem>
</Tabs>

## Limitations

These apply during the Beta, in addition to the [Native Playwright limitations](/web-apps/automated-testing/playwright/native#limitations):

| Area | Limitation | Workaround |
| :--- | :--- | :--- |
| Traces | Traces are uploaded to the job, but the test page doesn't open them yet. | Download them with the [Jobs API](/dev/api/jobs#list-job-assets). |
| Test steps | Steps are listed by Playwright's command names, such as `Frame.click` (shown as **FRAME.CLICK**), not by your test's step titles. | Expand a step to see its selector and value. |
| Skipped tests | Tests skipped before they start aren't listed in Sauce Labs. In Playwright Test, a test that skips itself after opening a page is listed as **Skipped**. | Your local report lists them. |
| Tests without a browser | Tests that don't use a browser, such as API tests, aren't sent to Sauce Labs. | Your local report lists them. |
| Expected failures | A pytest test marked `xfail` that fails as expected shows as **Passed**. | — |
| Job status with retries | A job whose only failure is a Flaky test's first attempt is **Failed**. | Check the test's **Flaky** status in Test Details. |
| Counts across Sauce Labs | Test Results, Builds, Insights, and the Sauce Labs APIs count jobs, not tests. One failed test makes its whole job fail. | Open the job to see per-test results. |
| Duration | A test's duration is its browser context's lifetime. | — |
| Job controls | The per-test view doesn't show the job's metadata, rename, share, or visibility controls. | — |
| Frameworks | Playwright Test for JavaScript and TypeScript, and pytest with pytest-playwright for Python. | — |
| Yarn Plug'n'Play | The JavaScript SDK can't load without a `node_modules` folder. | Set `nodeLinker: node-modules` in `.yarnrc.yml`. |

## More Information

- [Native Playwright on Sauce Labs](/web-apps/automated-testing/playwright/native)
- [`@saucelabs/playwright` on npm](https://www.npmjs.com/package/@saucelabs/playwright): the JavaScript and TypeScript
  SDK's README and release history
- [`saucelabs-playwright` on PyPI](https://pypi.org/project/saucelabs-playwright/): the Python SDK's README and
  release history
- [Playwright Test documentation](https://playwright.dev/docs/intro)
- [pytest-playwright documentation](https://playwright.dev/python/docs/test-runners)
- [Sauce Connect Proxy](/secure-connections/sauce-connect-5)
