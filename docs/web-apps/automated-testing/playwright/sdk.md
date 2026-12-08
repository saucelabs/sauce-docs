---
id: sdk
title: Playwright SDK
sidebar_label: Playwright SDK
description: Run your Playwright tests on Sauce Labs browsers with the Sauce Labs Playwright SDK, with per-test status, retries, and video in Sauce Labs. Available for Python during the Beta.
keywords:
- playwright
- python
- pytest
- pytest-playwright
- native-playwright
- sdk
---

import useBaseUrl from '@docusaurus/useBaseUrl';

<p><span className="sauceGreen">Beta</span></p>

The Sauce Labs Playwright SDK runs your existing Playwright tests on Sauce Labs browsers. You install one package and
set your credentials, and your tests run on Chromium, Firefox, or WebKit on Sauce Labs with no change to your test
code. Every test then appears in Sauce Labs with its name, status, retry attempts, and its own video.

During the Beta, the SDK is available for Python, with pytest and pytest-playwright. SDKs for JavaScript,
TypeScript, Java, and .NET are coming soon.

:::note Beta
The SDK and [Native Playwright](/web-apps/automated-testing/playwright/native) are in Beta. Settings and how
results appear in Sauce Labs may change before general availability.
:::

## What You'll Need

- A Sauce Labs account ([Log in](https://accounts.saucelabs.com/am/XUI/#login/) or sign up for a
  [free trial license](https://saucelabs.com/sign-up)), with virtual device concurrency in US West 1 or EU Central 1.
- Your Sauce Labs [username and access key](https://app.saucelabs.com/user-settings).
- Python 3.12 or later.
- A test suite that uses [pytest-playwright](https://playwright.dev/python/docs/test-runners) 0.10 or later,
  with pytest 8 or later.
- Playwright for Python 1.59 to 1.65, the versions Native Playwright supports.

## Install the SDK

The SDK is published on PyPI as [`saucelabs-playwright`](https://pypi.org/project/saucelabs-playwright/). Install
it in the virtual environment you run your tests from:

```bash
pip install saucelabs-playwright "playwright>=1.59,<1.66"
```

The `playwright` version range keeps your client at a version Native Playwright supports.

The SDK is a pytest plugin. Once it's installed, it's on for every pytest run in that environment that uses
pytest-playwright. To run the same tests on local browsers, turn it off with `SAUCE_PW_SDK_DISABLED=1`, or keep the
SDK in a separate virtual environment.

### Stay Up to Date During the Beta

We release fixes to the SDK often during the Beta. A new environment, such as a fresh CI runner, installs the latest
release automatically. To update an environment you reuse, run:

```bash
pip install --upgrade saucelabs-playwright
```

If you list the SDK in a requirements file, leave it without a version. Beta releases are numbered as pre-releases
of 1.0.0, such as `1.0.0b1`, so a specifier like `saucelabs-playwright>=1.0` matches none of them and the install
fails.

## Run Your Tests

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

## Configure the SDK

The SDK reads its settings from environment variables:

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

The pytest-playwright options you already use work the same way on Sauce Labs:

| pytest-playwright option | On Sauce Labs |
| :--- | :--- |
| `--browser chromium`, `firefox`, `webkit` | Each browser runs in its own Sauce Labs job. Repeat the option to run several. |
| `--device "Pixel 7"` | Emulates the device on a desktop browser. See [Mobile web testing](/web-apps/automated-testing/playwright/native#mobile-web-testing-with-device-emulation). |
| `--tracing retain-on-failure` or `on` | Uploads the traces pytest-playwright keeps to Sauce Labs. See [Traces](#traces). |
| Browser launch options | `args`, `channel`, `chromium_sandbox`, `firefox_user_prefs`, `headless`, `ignore_default_args`, `proxy`, and `timeout` apply to the Sauce Labs browser. Other launch options apply only on your machine. |

### Run Tests in Parallel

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

### Retries and Flaky Tests

Use [pytest-rerunfailures](https://pypi.org/project/pytest-rerunfailures/) to retry failed tests, with
`--reruns 1` or `@pytest.mark.flaky(reruns=1)`. Each rerun is listed as an attempt of the same test in Sauce Labs,
and a test that passes on a rerun shows as **Flaky**.

### Traces

With `--tracing retain-on-failure` or `--tracing on`, the SDK uploads each browser trace that pytest-playwright
keeps, up to 100 MiB each, to the test's job. Traces of API request contexts stay on your machine.

:::caution
Playwright traces contain each request's headers and cookies, and your test source code, so they can contain
secrets. Only enable tracing on Sauce Labs if that's acceptable for your account.
:::

During the Beta, Sauce Labs doesn't open traces from the test page yet. Download them from the job's assets with
the [Jobs API](/dev/api/jobs#list-job-assets) and open them in [Playwright Trace Viewer](https://trace.playwright.dev).

### Test Apps Behind Your Firewall

Start a [Sauce Connect Proxy](/secure-connections/sauce-connect-5) tunnel, wait until it reports that you may
start your tests, and set `SAUCE_TUNNEL_NAME` to its name. To test `localhost`, see
[Native Playwright: Test Apps Behind Your Firewall](/web-apps/automated-testing/playwright/native#test-apps-behind-your-firewall).

### Run Tests Locally

Set `SAUCE_PW_SDK_DISABLED=1` to run the same suite on local browsers, without creating Sauce Labs jobs:

```bash
SAUCE_PW_SDK_DISABLED=1 pytest
```

## Write Tests That Report Well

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

## View Your Results

Sauce Labs organizes an SDK run like this:

**Build** (one per run) → **jobs** (one per pytest worker per browser) → **tests**, grouped by file → **attempts**
(reruns)

### Test Results and Build Details

During the Beta, the **Test Results** and **Build Details** pages list jobs, not individual tests. A run with 4 workers on 2 browsers shows
as 8 jobs in one build. Each job is **Passed** or **Failed**.

A job is **Failed** if any attempt of any test in it failed. This includes a Flaky test whose first attempt failed.
A test marked `xfail` that fails as expected counts as passed.

### Test Details

Open a job to see its tests. The page opens on a test, starting with the first failed test if there is one. For
each test you see:

- its name, file, and status: **Passed**, **Failed**, **Flaky**, or **Errored**
- the operating system, browser, and duration
- **Attempt N of M** when the test was rerun, with a picker to switch between attempts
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

- each test's file path, name, line number, and result
- the build name, a run ID, the number of pytest-xdist workers, and your Python, pytest, and Playwright versions
- the browser, the platform, and the launch options that apply on Sauce Labs, including `proxy` with its
  username and password
- the traces pytest-playwright keeps, if you turn tracing on

:::caution
Test steps show the text your tests type with `fill`, including passwords, and traces contain request headers,
cookies, and your test source code. Use test-only credentials in tests you run on Sauce Labs.
:::

## Troubleshooting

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

## Limitations

These apply during the Beta, in addition to the [Native Playwright limitations](/web-apps/automated-testing/playwright/native#limitations):

| Area | Limitation | Workaround |
| :--- | :--- | :--- |
| Traces | Traces are uploaded to the job, but the test page doesn't open them yet. | Download them with the [Jobs API](/dev/api/jobs#list-job-assets). |
| Test steps | Steps are listed by Playwright's command names, such as `Frame.click` (shown as **FRAME.CLICK**), not by your test's step titles. | Expand a step to see its selector and value. |
| Skipped tests | Skipped tests aren't listed in Sauce Labs. | Your local pytest report lists them. |
| Expected failures | A test marked `xfail` that fails as expected shows as **Passed**. | — |
| Job status with reruns | A job whose only failure is a Flaky test's first attempt is **Failed**. | Check the test's **Flaky** status in Test Details. |
| Counts across Sauce Labs | Test Results, Builds, Insights, and the Sauce Labs APIs count jobs, not tests. One failed test makes its whole job fail. | Open the job to see per-test results. |
| Duration | A test's duration is its browser context's lifetime. | — |
| Job controls | The per-test view doesn't show the job's metadata, rename, share, or visibility controls. | — |
| Frameworks | pytest with pytest-playwright only. | — |

## More Information

- [Native Playwright on Sauce Labs](/web-apps/automated-testing/playwright/native)
- [`saucelabs-playwright` on PyPI](https://pypi.org/project/saucelabs-playwright/): the SDK's README and release history
- [pytest-playwright documentation](https://playwright.dev/python/docs/test-runners)
- [Sauce Connect Proxy](/secure-connections/sauce-connect-5)
