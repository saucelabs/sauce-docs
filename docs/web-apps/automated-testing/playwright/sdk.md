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

The SDK works the same way in every language it supports. You keep your test runner, its options, and its reports,
and the SDK sends each browser to Sauce Labs. What differs between languages is listed in
[Supported Languages](#supported-languages).

:::note Beta
The SDK and [Native Playwright](/web-apps/automated-testing/playwright/native) are in Beta. Settings and how
results appear in Sauce Labs may change before general availability.
:::

## What You'll Need

- A Sauce Labs account ([Log in](https://accounts.saucelabs.com/am/XUI/#login/) or sign up for a
  [free trial license](https://saucelabs.com/sign-up)), with virtual device concurrency in US West 1 or EU Central 1.
- Your Sauce Labs [username and access key](https://app.saucelabs.com/user-settings).
- A test suite in a [supported language](#supported-languages), with its runtime and test runner.

## Supported Languages

During the Beta, the SDK is available for JavaScript and TypeScript, and for Python. SDKs for Java and .NET are
coming soon. Each SDK uses the options your test runner already has, so this table is the main difference between
them:

| | JavaScript and TypeScript | Python |
| :--- | :--- | :--- |
| Package | [`@saucelabs/playwright`](https://www.npmjs.com/package/@saucelabs/playwright) on npm | [`saucelabs-playwright`](https://pypi.org/project/saucelabs-playwright/) on PyPI |
| Runtime | Node.js 18.19 or later | Python 3.12 or later |
| Test runner | [Playwright Test](https://playwright.dev/docs/intro) (`@playwright/test`) | pytest 8 or later with [`pytest-playwright`](https://playwright.dev/python/docs/test-runners) 0.10 or later |
| When the SDK is on | When you load it through `NODE_OPTIONS` on the test command | For every `pytest-playwright` run in the environment it's installed in |
| Choose browsers | `projects` with `browserName` `chromium`, `firefox`, or `webkit` | `--browser chromium`, `firefox`, or `webkit`, repeated to run several |
| Emulate a device | `use: { ...devices['Pixel 7'] }` | `--device "Pixel 7"` |
| Run tests in parallel | `workers` | [pytest-xdist](https://pypi.org/project/pytest-xdist/), such as `-n 4` |
| Concurrency a run uses | Up to `workers` | Up to workers × browsers |
| Retry failed tests | `retries` | [pytest-rerunfailures](https://pypi.org/project/pytest-rerunfailures/), such as `--reruns 1` |
| Keep traces | `use: { trace: 'retain-on-failure' }` or `'on'` | `--tracing retain-on-failure` or `on` |
| Launch options sent to Sauce Labs | `args`, `channel`, `chromiumSandbox`, `firefoxUserPrefs`, `headless`, `ignoreDefaultArgs`, `proxy`, `timeout` | `args`, `channel`, `chromium_sandbox`, `firefox_user_prefs`, `headless`, `ignore_default_args`, `proxy`, `timeout` |
| Debug messages | `DEBUG=saucelabs:playwright` | — |

Other launch options apply only on your machine. In JavaScript and TypeScript, `connectOptions` is ignored, since
every browser runs on Sauce Labs, and the SDK warns once. To emulate a device, see
[Mobile web testing](/web-apps/automated-testing/playwright/native#mobile-web-testing-with-device-emulation).

## Run Your Tests

Set your credentials and a build name in the environment of the test command:

```bash
export SAUCE_USERNAME="your-username"
export SAUCE_ACCESS_KEY="your-access-key"
export SAUCE_BUILD_NAME="checkout-e2e-$CI_PIPELINE_ID"
```

Then install the SDK and run your tests:

<Tabs groupId="sdk-lang">
<TabItem value="js" label="JavaScript/TypeScript" default>

Install the SDK in your Playwright Test project. npm doesn't install it next to a Playwright Test version older
than 1.59.

```bash
npm install --save-dev @saucelabs/playwright
```

Installing the SDK changes nothing on its own. Load it through `NODE_OPTIONS` on the test command:

```bash
NODE_OPTIONS="--require @saucelabs/playwright/register" npx playwright test
```

Set `NODE_OPTIONS` on the test command only, not for the whole CI job. Every Node.js program reads it, so a step
such as `npm ci` fails if it runs before the SDK is installed. If `NODE_OPTIONS` already holds options, add this one
to them. With Yarn, use the `node-modules` linker.

To run tests from the Playwright extension for VS Code, add `NODE_OPTIONS` to the extension's `playwright.env`
setting, and start VS Code with `SAUCE_USERNAME` and `SAUCE_ACCESS_KEY` in its environment.

To update to the latest release, run `npm install --save-dev @saucelabs/playwright@latest`. Beta releases are
numbered as pre-releases of 1.0.0, such as `1.0.0-beta.1`.

</TabItem>
<TabItem value="python" label="Python">

Install the SDK in the virtual environment you run your tests from. The `playwright` version range keeps your client
at a version Native Playwright supports.

```bash
pip install saucelabs-playwright "playwright>=1.59,<1.66"
```

The SDK is a pytest plugin, so it's on as soon as it's installed. Run pytest as usual:

```bash
pytest --browser chromium --browser firefox --tracing retain-on-failure
```

To update an environment you reuse, run `pip install --upgrade saucelabs-playwright`. A fresh environment, such as
a new CI runner, installs the latest release. If you list the SDK in a requirements file, leave it without a
version: Beta releases are numbered as pre-releases of 1.0.0, such as `1.0.0b1`, so a specifier like
`saucelabs-playwright>=1.0` matches none of them and the install fails.

</TabItem>
</Tabs>

Open [Test Results](https://app.saucelabs.com/dashboard/tests/vdc) in Sauce Labs to see the run. Each job opens on its
tests.

Your local test output, reports, and exit code are the same as when you run locally. In Playwright Test's HTML
report, each test that ran on Sauce Labs has a **Sauce Labs job** annotation with its job ID.

We release fixes to the SDK often during the Beta, so update it regularly.

## Configure the SDK

The SDK reads its settings from environment variables. Set them in the environment of the test command: a
`playwright.config.ts` or `conftest.py` that loads them, as dotenv does, sets them too late. Everything else, such
as browsers, workers, retries, and traces, you set with your test runner's own options. See
[Supported Languages](#supported-languages).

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

### Run Tests in Parallel

Each test runner worker runs its tests in one Sauce Labs job per browser, and each Sauce Labs browser uses one
concurrency slot while it runs. All jobs of a run share one build. Keep the browsers a run opens at once at or below
your Sauce Labs concurrency:

- In Playwright Test, `workers` limits the whole run, across all projects, so a run uses up to `workers` slots.
- In pytest, each worker runs every browser you list, so `pytest -n 4 --browser chromium --browser webkit` uses up
  to 8 slots and creates 8 jobs.

Which tests share a job depends on the runner:

- Playwright Test starts a new worker after a test fails, and when a worker moves to another project, so a run has
  more jobs than `workers`.
- pytest-xdist sends tests to whichever worker is free, so the tests of one file can end up in different jobs. Add
  `--dist loadfile` to keep each file's tests in the same job.
- If you split a run across CI machines, such as with Playwright Test's sharding, each part is a run of its own. Set
  `SAUCE_BUILD_NAME` to the same value in every part to keep them in one build.

If your account is at its concurrency limit, the Python SDK waits for a free slot. The JavaScript and TypeScript SDK
waits up to about five minutes, then fails the test.

### Retries and Flaky Tests

Turn on retries with your test runner's option. Sauce Labs lists every attempt under the same test, and a test that
passes on a retry shows as **Flaky**. In Playwright Test, each retry runs in a new worker, so in a new Sauce Labs job
with a new browser, and the failed attempt's job shows as **Failed**.

### Traces

The SDK uploads each browser trace that Playwright keeps, up to 100 MiB each, to the test's job. Turn tracing on
with your test runner's option. Traces of API request contexts aren't uploaded:

- In JavaScript and TypeScript, the SDK removes what API request contexts record (the `request` fixture and
  `request.newContext()`), and the data, headers, and query of each API call in your test's own steps. Up to
  Playwright 1.62, calls made with a page's `context.request` are part of the browser's trace, so they're uploaded
  with it. In Playwright's HTML report, a test whose trace was uploaded has a **Sauce Labs trace** annotation.
- In Python, traces of API request contexts stay on your machine.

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

Set `SAUCE_PW_SDK_DISABLED=1` in the environment of the test command to run the same suite on local browsers,
without creating Sauce Labs jobs. In JavaScript and TypeScript, you can also leave
`--require @saucelabs/playwright/register` out of `NODE_OPTIONS`. In Python, you can keep the SDK in a separate
virtual environment.

## Write Tests That Report Well

The SDK reports each test through the browser your test runner gives it. Tests that use the runner's `page` or
`context` fixture, or Playwright Test's `browser` fixture, run on Sauce Labs and need no changes. Some patterns
report less:

- A test that uses no browser, such as an API test, sends nothing to Sauce Labs. A run of only such tests shows
  nothing there.
- In Playwright Test, a browser that a test launches itself, as with `chromium.launch()`, runs on your machine, and
  the SDK warns once. A test that only uses a page opened in a `beforeAll` hook or a worker fixture counts toward its
  job's result, but Sauce Labs doesn't know its name.
- In Python, a test that creates its own browser context and closes it in the test body shows as **Errored**, even
  when it passed. Create the context in a fixture that closes it after the test:

```python title="conftest.py"
import pytest


@pytest.fixture
def mobile_page(browser, base_url):
    context = browser.new_context(viewport={"width": 390, "height": 844}, base_url=base_url)
    yield context.new_page()
    context.close()
```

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

A problem in the SDK itself never fails a test or changes the run's exit code. In JavaScript and TypeScript, the
SDK's messages start with `Sauce Playwright SDK:`, and `DEBUG=saucelabs:playwright` prints more detail.

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| The run stops before any test with a message about `SAUCE_USERNAME` or `SAUCE_ACCESS_KEY`, though your config loads them | The SDK reads its settings when the test command starts, before `playwright.config.ts` or `conftest.py` runs | Set the variables in the environment of the test command. |
| The run stops, or browser tests fail at once, with a message about your credentials | Sauce Labs rejected the credentials | Check `SAUCE_USERNAME`, `SAUCE_ACCESS_KEY`, and `SAUCE_REGION`. To run locally, set `SAUCE_PW_SDK_DISABLED=1`. |
| Tests fail with a message that your Playwright version isn't supported or isn't installed | Sauce Labs doesn't run your Playwright version | Install Playwright 1.59 to 1.65. The message lists the supported versions. |
| Tests fail with "launchOptions.channel is only supported on Windows 11" | `channel` is set and the platform is Linux | Remove `channel`. Branded Chrome and Edge aren't available on Native Playwright. |
| Tests wait a long time before starting, or fail with "no Sauce Labs browser within 300 s" | No free concurrency slot | Lower the number of workers or browsers, or run when fewer of your team's sessions are in use. |
| Tests still run on local browsers | The SDK isn't on, or the tests don't use a browser fixture | In JavaScript and TypeScript, check that `NODE_OPTIONS` reaches the test command (in VS Code, the `playwright.env` setting). Check that tests use the runner's browser fixtures. See [Write Tests That Report Well](#write-tests-that-report-well). |
| Your local runs now go to Sauce Labs (Python) | The SDK is on for every pytest-playwright run in its environment | Set `SAUCE_PW_SDK_DISABLED=1`, or use a separate virtual environment. |
| `npm ci` or another tool fails to find `@saucelabs/playwright/register` | `NODE_OPTIONS` is set for more than the test command | Set `NODE_OPTIONS` on the test command only. |
| Every program fails to start with Yarn | Yarn's Plug'n'Play has no `node_modules` folder, so Node.js can't find the SDK | Set `nodeLinker: node-modules` in `.yarnrc.yml`. |
| The run stops with `Unknown SAUCE_REGION` (Python) | The region name isn't recognized | Use `us-west-1` or `eu-central-1`. |
| Tests error with `Unsupported OS/browser/version/device combo` (Python) | `SAUCE_PW_SDK_PLATFORM_NAME` isn't a platform Native Playwright offers | Use `Linux` or `Windows 11`. |
| A test shows **Errored** but passed locally (Python) | The test closed a browser context it created itself | [Create extra contexts in a fixture](#write-tests-that-report-well). |
| pytest prints a **Sauce Labs** warning at the end of the run | The SDK couldn't send a job's status or a trace in time | Your test results are unaffected. Check the network path to Sauce Labs. |
| Your Playwright report or trace shows `page.evaluate` steps you didn't write | On some Playwright versions the JavaScript SDK can't hide the calls that tell Sauce Labs which test is running | Nothing to fix. The SDK warns once. |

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
