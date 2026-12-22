---
id: ai-authoring
title: Overview
sidebar_label: Overview
description: "Create automated web, mobile web, and mobile app test cases from natural-language prompts with Sauce AI for Test Authoring, then review, save, run, and schedule them."
---
import useBaseUrl from '@docusaurus/useBaseUrl';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Sauce Labs has introduced AI-powered capabilities for Test Authoring, allowing you to create automated test cases using natural-language prompts. Sauce AI for Test Authoring understands your instructions, interacts with your web or mobile application in real-time, and generates structured, editable test cases that can be reviewed, refined, saved, and run across supported browsers, virtual devices, and real devices.

## Availability

Sauce AI for Test Authoring is available on free, self-service, and Enterprise plans.

| Plan | Access | Test case generations |
| :---- | :---- | :---- |
| Free | Included | Up to 25 generations |
| Self-service | Included | Up to 25 generations |
| Enterprise | Included | Contact your account team |

A *generation* is one run of the AI agent that produces or regenerates a test case. Editing, saving, running, and scheduling a test case you have already generated does not consume a generation.

Need more than the included allowance? **[Contact us](https://saucelabs.com/contact-us)**.

## Prerequisites

* You must have available **[Real Device Concurrency](/docs/basics/acct-team-mgmt/concurrency/managing-concurrency.md#concurrency-types) or [Virtual Device Concurrency](/docs/basics/acct-team-mgmt/concurrency/managing-concurrency.md#concurrency-types)** to generate and run test cases.

* For native mobile app testing, you must upload your **[Android or iOS application builds to App Management](/docs/mobile-apps/app-storage.md#uploading-apps)** before creating test cases.

## Available Test Authoring Experiences

You can use Sauce AI for Test Authoring through either the Sauce Labs user interface or the AI Test Authoring API, depending on your preferred workflow.

| Workflow | Description |
| :---- | :---- |
| Low-Code Workflow | Use the Test Authoring UI in the Sauce Labs platform to generate, review, edit, save, organize, schedule, and run test cases without writing any code. |
| Programmatic Workflow | Use the **[AI Test Authoring API](https://docs.saucelabs.com/dev/api/test-authoring/#description/what-youll-need)**, **MCP**, or **IDE plugins** to generate, manage, and execute AI-authored tests from your development tools, editor, or CI/CD pipeline. Generate test code for supported automation frameworks so it integrates seamlessly with your existing repository and development workflow. The same capabilities available in the UI, including test generation, management, and execution, are also available through these programmatic interfaces. |

## Supported Languages and Frameworks

Any test case you author can be exported as source code in the language and framework your team already uses, for web, iOS, and Android:

| Language | Web | Mobile iOS | Mobile Android |
|---|---|---|---|
| **JavaScript** | WebdriverIO, WDI5, Playwright | Appium | Appium |
| **TypeScript** | WebdriverIO, WDI5, Playwright | Appium | Appium |
| **Python** | Selenium | Appium | Appium |
| **Java** | Selenium | Appium | Appium, Espresso |
| **C#** | Selenium | Appium | Appium |
| **Swift** | — | XCUITest | — |
| **Kotlin** | — | — | Espresso |

Exported code runs anywhere you already run tests, including outside Sauce Labs. See **[Generate the Script Code](/docs/sauce-ai/test-authoring/generate-the-script-code.md)**.

## Test Authoring Workflow

| Workflow | Description | Reference |
| ----- | ----- | ----- |
| **Generate Your Test Case** | Create AI-generated test cases by describing your testing scenario in natural language. Sauce AI for Test Authoring interprets your instructions and generates a structured, editable test flow that you can review before execution. | **[See more](/docs/sauce-ai/test-authoring/generate-your-test-case.md)**  |
| **Generate the Test Script** | Convert your saved AI-generated test case into an executable automation script. Choose your preferred programming language and supported automation framework to integrate the test into your existing automation workflow. | **[See more](/docs/sauce-ai/test-authoring/generate-the-script-code.md)** |
| **Manage Your Test Cases** | View, organize, search, edit, duplicate, or delete your existing test cases. You can also refine test flows using natural-language prompts and keep your test library organized as it grows. | **[See more](/docs/sauce-ai/test-authoring/manage-your-test-cases.md)**|
| **Data Variables** | Store reusable values such as usernames, passwords, and URLs as variables and reference them in prompts with `{{variable_name}}` syntax, both in the UI and through the API. | **[See more](/docs/sauce-ai/test-authoring/data-variables.md)** |
| **Run Your Test Cases** | Run individual test cases across supported browsers, operating systems, virtual devices, and real devices. Monitor test execution progress and review results.  | **[See more](/docs/sauce-ai/test-authoring/run-your-test-cases.md)** |
| **Create and Manage Test Suites** | Add and organize related test cases into reusable test suites based on features, workflows, or testing objectives. You can create, update, rename, and maintain test suites from a single location. | **[See more](/docs/sauce-ai/test-authoring/create-and-manage-test-suites.md)** |
| **Run Your Test Suite** | Run all test cases contained within a test suite as a single automated test run. Each test case runs using its configured browser, platform, and device settings, making it easy to validate complete application workflows. | **[See more](/docs/sauce-ai/test-authoring/run-your-test-suite.md)** |
| **Self-Healing** (Beta) | Let Sauce AI recover a run when an element's selector has changed, and review every healed command, with its previous and new selector and a confidence level, in the test results. | **[See more](/docs/sauce-ai/self-healing.md)** |
| **Schedule Your Test Runs** | Schedule test cases or test suites to run automatically at a specified date and time or on a recurring schedule, helping you automate regression, smoke, and continuous testing workflows. | **[See more](/docs/sauce-ai/test-authoring/schedule-your-test-runs.md)** |
| **View Your Test Results** | Review detailed test execution results, including test status, videos, screenshots, logs, network data, metadata, and other debugging artifacts to analyze test behavior and troubleshoot failures. | **[See more](/docs/sauce-ai/test-authoring/view-your-test-results.md)** |