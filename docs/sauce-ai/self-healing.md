---
id: self-healing
title: Self-Healing (Beta)
sidebar_label: Self-Healing
description: "Use self-healing to keep Sauce AI test runs going when an element's selector changes, and review which commands were healed in Test Details, Test Results, and Build Details."
---

import useBaseUrl from '@docusaurus/useBaseUrl';

<p><span className="sauceYellow">Beta release</span></p>

:::note
Self-healing is available only to organizations that have it enabled. Features and labels may change before general availability.
:::

Tests find elements on a page with selectors, such as `data-test="checkout"`. When your application changes and a selector no longer matches, the test fails even if the application works. Self-healing reduces these failures. When a selector finds nothing during a test run, Sauce AI looks for the element in other ways and, if it is confident it found the right one, uses it so the test can continue.

You can turn on self-healing when you run a test case or a test suite, or create a scheduled run in Test Authoring, and then see which commands were healed in the test results.

## Supported Tests

In Beta, self-healing works for:

- Web tests that you author and run in Sauce AI Test Authoring.

Self-healing doesn't support:

- Mobile app tests.
- Tests that you export and run outside Sauce Labs, such as test code in your own repository.

## How Self-Healing Works

Self-healing applies only to commands that look up an element, such as **Find element**. Commands that don't look up an element, such as navigating to a URL, sending keys, or getting the page title, are never healed.

Self-healing fixes only elements whose selector changed, for example when an ID or attribute was renamed. It doesn't fix failures caused by timing, network issues, test data, or layout changes.

When the original selector of a command finds nothing, Sauce AI searches the page for the element and calculates how confident it is in the match:

| Confidence | What happens |
| --- | --- |
| **85% or higher** | Sauce AI uses the new element for this run, and the test continues. The command is marked **Healed**. |
| **Below 85%** | Sauce AI doesn't use the match. The test fails at this command, and nothing after it runs. The command is marked **Couldn't heal**. |

A failure below 85% confidence can mean that your application changed in a way that needs attention, or that there is a bug. Review the command to decide whether to update the test case or fix the application.

:::note
In Beta, a heal applies only to the run in which it happens. Your saved test case doesn't change. To keep a healed selector, update the test case.
:::

## Enable Self-Healing

### Prerequisites

- Self-healing must be enabled for your organization. If you don't see the **Self-healing** toggle, contact your organization admin.

{/* TODO: Confirm on staging whether an org admin turns on self-healing in Organization Settings, and add the steps to this section. */}

### Turn On Self-Healing for a Test Case Run

**Step 1:** In Sauce Labs, click **Test Authoring**, and then click **Test Cases and Suites**.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-navigation.png')} alt="Test Cases and Suites option under Test Authoring in the left navigation menu" width="100%"/>

**Step 2:** Click **Run Test** next to the test case. For more information, see [Run Test Cases](/sauce-ai/test-authoring/run-your-test-cases/).

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-run-test.png')} alt="Run Test option next to each test case on the Test Cases and Suites page" width="100%"/>

**Step 3:** In the **Test Across Devices** dialog, turn on the **Self-healing** toggle, and then click **Run Tests**.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-run-settings.png')} alt="Self-healing toggle with the Beta label turned on in the Test Across Devices dialog" width="700"/>

### Turn On Self-Healing for a Test Suite Run

When you run a test suite with self-healing turned on, self-healing applies to every test case in the suite. Use this to keep a full regression run going when small selector changes would otherwise fail several tests at once.

**Step 1:** In Sauce Labs, click **Test Authoring**, and then click **Test Cases and Suites**.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-navigation.png')} alt="Test Cases and Suites option under Test Authoring in the left navigation menu" width="100%"/>

**Step 2:** Click **Group by**, and then select **Test Suites**.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-group-by-suites.png')} alt="Group by list on the Test Authoring page with Test Suites selected" width="100%"/>

**Step 3:** Click **Run Suite** next to the test suite. For more information, see [Run Test Suite](/sauce-ai/test-authoring/run-your-test-suite/).

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-run-suite.png')} alt="Run Suite option next to each test suite on the Test Authoring page" width="100%"/>

**Step 4:** In the **Test Across Devices** dialog, turn on the **Self-healing** toggle, and then click **Run Tests**.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-suite-run-settings.png')} alt="Self-healing toggle with the Beta label turned on in the Test Across Devices dialog for a test suite" width="700"/>

### Turn On Self-Healing for a Scheduled Run

**Step 1:** In Sauce Labs, click **Test Authoring**, and then click **Scheduled Runs**.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-scheduled-runs.png')} alt="Scheduled Runs option under Test Authoring in the left navigation menu" width="100%"/>

**Step 2:** Click **Create Scheduled Run**, or edit an existing scheduled run. For more information, see [Schedule Test Runs](/sauce-ai/test-authoring/schedule-your-test-runs/).

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-create-schedule.png')} alt="Create Scheduled Run button on the Schedules page" width="100%"/>

**Step 3:** Under **Run as**, turn on the **Self-healing** toggle, and then click **Save Schedule**.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-schedule-toggle.png')} alt="Self-healing toggle with the Beta label turned on under Run as on the Scheduled Run page" width="600"/>

Every run that the schedule starts uses self-healing. If an element can't be found during a run, Sauce AI tries to locate it and continue instead of failing the step.

:::tip
Keep self-healing turned off for critical flows, such as checkout, payments, or sign-in. A test that runs without self-healing fails on any change, so a person always checks it.
:::

## Self-Healing Statuses

After a run with self-healing turned on, Sauce AI shows a badge on the test, on each test step, and on each healed command.

| Status | On the test | On a step or command |
| --- | --- | --- |
| **Healed** | At least one command was healed, and every heal was used. | The command was healed, or the step has at least one healed command. |
| **Couldn't heal** | The test failed on a command that self-healing couldn't fix. This status always appears with a failed test. | The command couldn't be healed, and the test stopped at this command. |
| **Nothing healed** | Self-healing was on, but no command needed it. | Not used for steps or commands. |

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-statuses.png')} alt="Test results with the Couldn't heal, Nothing healed, and Healed badges next to the test names" width="618"/>

A test shows one badge. If a test both healed some commands and then failed on a command that couldn't be healed, it shows **Couldn't heal**. Tests that ran with self-healing turned off show no badge.

## Review Healed Commands in Test Details

**Step 1:** Open the test results, and then click the test to open **Test Details**. For more information, see [View Test Results](/sauce-ai/test-authoring/view-your-test-results/).

Under the test name, the **Self-healing** line shows how many commands were healed and in which steps. To go to the first healed command, click **Jump to first heal**.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-summary.png')} alt="Self-healing line under the test name in Test Details, with the number of healed commands, the healed steps, and the Jump to first heal link" width="100%"/>

**Step 2:** In the **Commands** list, find the test steps with a self-healing badge. A step that self-healing fixed shows **Healed**.

When you expand a healed step, a line shows what changed and how confident Sauce AI was in the match, for example **Very strong match · 99% confidence**.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-commands.png')} alt="Click on Add to cart step with the Healed badge in the Commands list of Test Details" width="100%"/>

A step that self-healing couldn't fix shows **Couldn't heal**, and the test stops at that step.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-couldnt-heal.png')} alt="Click on an element step with the Couldn't heal badge in the Commands list of Test Details" width="100%"/>

**Step 3:** Click the healed command to see the original selector and the selector that self-healing used. The original selector is shown in red, and the new one in green. To copy the new selector, click **Copy**.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-selector-diff.png')} alt="Healed Find element command opened to show the original selector in red and the new selector in green" width="672"/>

**Step 4:** To see a heal in the test video, click a healing marker on the video timeline. The video jumps to that moment. To move between heals, click **Previous heal** or **Next heal**.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-video.png')} alt="Video timeline in Test Details with healing markers and the Previous heal and Next heal links" width="600"/>

If self-healing was on but no command needed it, the test shows the **Nothing healed** badge.

## View Self-Healing Results in Test Results and Build Details

On the **Test Results** page, finished runs that had self-healing turned on show a self-healing badge next to the test name. Hover over the badge to see a summary of what self-healing did in the run, and click **Open test details** to go to the test. To show only certain results, use the **Self-healing** filter at the top of the page.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-test-results.png')} alt="Test Results with the Self-healing filter, a Healed badge next to a test name, and the hover card that opens from the badge" width="100%"/>

On the **Build Details** page, the summary shows how many tests were healed. To filter the tests in the build, click the **Healing result** list next to **View by**, and then select one or more options:

- **Couldn't heal**
- **Healed**
- **Nothing healed**

To remove the filter, click **Clear**.

<img src={useBaseUrl('/img/ai-authoring/self-healing/self-healing-build-details.png')} alt="Build Details with the healed count in the summary and the Healing result filter open, showing the Couldn't heal, Healed, and Nothing healed options" width="838"/>

## Related Topics

- [Run Test Cases](/sauce-ai/test-authoring/run-your-test-cases/)
- [Run Test Suite](/sauce-ai/test-authoring/run-your-test-suite/)
- [Schedule Test Runs](/sauce-ai/test-authoring/schedule-your-test-runs/)
- [View Test Results](/sauce-ai/test-authoring/view-your-test-results/)
