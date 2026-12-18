---
id: integrations-overview
title: Getting Started with Sauce Labs Integrations
sidebar_label: Getting Started
hide_table_of_contents: true
---

import useBaseUrl from '@docusaurus/useBaseUrl';

Sauce Labs integrates with the most important tools for your SDLC. Whether you need to connect an AI agent, hook up your CI/CD system, or add enhanced functionality like email testing, test results management, or accessibility testing, Sauce Labs has you covered.

We partner with the top companies in the industry to bring you a complete solution for your testing needs. We also integrate seamlessly with the best open source tools in the ecosystem.

Looking for community-built test frameworks such as Maestro or Vibium? See [Community Frameworks](/basics/community-frameworks).
## AI Agents and Assistants

[Sauce MCP](/sauce-ai/sauce-mcp) is a hosted [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server that lets your AI assistant or agent talk to Sauce Labs directly. Your agent can discover and drive real devices, author and run test cases, and inspect jobs, builds, and test artifacts using natural language. Sauce MCP works with any MCP-compatible client, including:

<div className="client-grid">
  <a className="client-tile" href="/sauce-ai/sauce-mcp-getting-started"><img src={useBaseUrl('img/sauce-mcp/clients/claude.svg')} alt="Claude logo" /><span>Claude</span></a>
  <a className="client-tile" href="/sauce-ai/sauce-mcp-getting-started"><img src={useBaseUrl('img/sauce-mcp/clients/cursor.svg')} alt="Cursor logo" /><span>Cursor</span></a>
  <a className="client-tile" href="/sauce-ai/sauce-mcp-getting-started"><img src={useBaseUrl('img/sauce-mcp/clients/windsurf.svg')} alt="Windsurf logo" /><span>Windsurf</span></a>
  <a className="client-tile" href="/sauce-ai/sauce-mcp-getting-started"><img src={useBaseUrl('img/sauce-mcp/clients/vscode.png')} alt="Visual Studio Code logo" /><span>VS Code (Copilot)</span></a>
  <a className="client-tile" href="/sauce-ai/sauce-mcp-getting-started"><img src={useBaseUrl('img/sauce-mcp/clients/intellij.svg')} alt="IntelliJ IDEA logo" /><span>IntelliJ</span></a>
  <a className="client-tile" href="/sauce-ai/sauce-mcp-getting-started"><img src={useBaseUrl('img/sauce-mcp/clients/antigravity.png')} alt="Antigravity logo" /><span>Antigravity</span></a>
  <a className="client-tile" href="/sauce-ai/sauce-mcp-getting-started"><img src={useBaseUrl('img/sauce-mcp/clients/gemini.svg')} alt="Google Gemini logo" /><span>Gemini CLI</span></a>
  <a className="client-tile" href="/sauce-ai/sauce-mcp-getting-started"><img src={useBaseUrl('img/sauce-mcp/clients/goose.png')} alt="Goose logo" /><span>Goose</span></a>
  <a className="client-tile" href="/sauce-ai/sauce-mcp-getting-started"><img src={useBaseUrl('img/sauce-mcp/clients/openai.svg')} alt="OpenAI Codex logo" /><span>Codex</span></a>
</div>

See [Connect your AI client](/sauce-ai/sauce-mcp-getting-started) for setup instructions.

## CI/CD Tools

Your CI/CD process needs automated testing in order to be successful. Sauce Labs integrates with every tool in the ecosystem.

<div className="box-wrapper" markdown="1">
  <div className="box box1 card">
    <div className="container">
        <a href="/basics/integrations/gitlab">
            <img src={useBaseUrl('img/integrations/gitlab.png')} alt="GitLab logo" width="50" />
            <h3>GitLab</h3>
        </a>
    </div>
  </div>
  <div className="box box2 card">
    <div className="container">
        <a href="/dev/cli/saucectl/usage/ci/github-actions/"><img src={useBaseUrl('img/integrations/github-actions.png')} alt="Github logo" width="50" />
            <h3>GitHub Actions</h3>
        </a>
    </div>
  </div>
  <div className="box box3 card">
    <div className="container">
        <a href="/basics/integrations/azure"> <img src={useBaseUrl('img/integrations/azure-devops.png')} alt="Azure DevOps logo" width="50" />
        <h3>Azure DevOps</h3>
        </a>
   </div>
  </div>
  <div className="box box4 card">
    <div className="container">
        <a href="/basics/integrations/jenkins/"><img src={useBaseUrl('img/integrations/jenkins.png')} alt="Jenkins logo" width="50" />
        <h3>Jenkins</h3>
        </a>
    </div>
  </div>
  <div className="box box5 card">
    <div className="container">
        <a href="https://circleci.com/docs/browser-testing/#sauce-labs"><img src={useBaseUrl('img/integrations/circle-ci.png')} alt="CircleCI logo" width="50" />
        <h3>CircleCI</h3>
        </a>
    </div>
  </div>
  <div className="box box6 card">
    <div className="container">
        <a href="https://codefresh.io/"><img src={useBaseUrl('img/integrations/codefresh-small.png')} alt="Codefresh logo" width="50" />
        <h3>Codefresh</h3>
        </a>
    </div>
  </div>

  <div className="box box7 card">
    <div className="container">
        <a href="https://docs.travis-ci.com/user/sauce-connect/"><img src={useBaseUrl('img/integrations/travis-ci.png')} alt="Travis CI logo" width="50" />
        <h3>Travis CI</h3>
        </a>
    </div>
  </div>
  <div className="box box8 card">
    <div className="container">
        <a href="/basics/integrations/bitbucket/"><img src={useBaseUrl('img/integrations/bitbucket.svg')} alt="Bitbucket logo" width="50" />
        <h3>Bitbucket</h3>
        </a>
    </div>
  </div>
  <div className="box box9 card">
    <div className="container">
        <a href="https://docs.cloudbees.com/docs/cloudbees-codeship/latest/basic-continuous-integration/browser-testing#_sauce_labs"><img src={useBaseUrl('img/integrations/cloudbees.png')} alt="Cloudbees logo" width="50" />
        <h3>CloudBees (hosted Jenkins)</h3>
        </a>
   </div>
  </div>
  <div className="box box10 card">
    <div className="container">
        <a href="/basics/integrations/teamcity/"><img src={useBaseUrl('img/integrations/teamcity.png')} alt="TeamCity logo" width="50" />
        <h3>TeamCity</h3>
        </a>
    </div>
  </div>
  <div className="box box11 card">
    <div className="container">
        <a href="https://developer.harness.io/tutorials/build-code/ci-saucelabs-background-step/"><img src={useBaseUrl('img/integrations/harness-logo.png')} alt="Harness logo" width="50" />
        <h3>Harness</h3>
        </a>
    </div>
  </div>
</div>

## Accessibility

<div className="box-wrapper" markdown="1">
  <div className="box box1 card">
    <div className="container">
        <a href="/basics/integrations/deque/"><img src={useBaseUrl('img/integrations/axe-core.png')} alt="Deque logo" width="50"/>
        <h3>axe-core (by Deque)</h3>
        </a>
    </div>
  </div>
  <div className="box box2 card">
    <div className="container">
        <a href="/basics/integrations/evinced"> <img src={useBaseUrl('img/integrations/evinced.png')} alt="Evinced logo" width="50"/>
        <h3>Evinced</h3>
        </a>
    </div>
  </div>
</div>

## Automation Tools

<div className="box-wrapper" markdown="1">
  <div className="box box1 card">
    <div className="container">
        <a href="/web-apps/automated-testing/selenium/quickstart/"> <img src={useBaseUrl('img/integrations/logo-selenium.webp')} alt=" logo" width="40" />
        <h3>Selenium</h3>
        </a>
    </div>
  </div>
  <div className="box box2 card">
    <div className="container">
        <a href="/mobile-apps/automated-testing/espresso-xcuitest/espresso/"> <img src={useBaseUrl('img/integrations/logo-espresso.webp')} alt=" logo" width="40" />
        <h3>Espresso</h3>
        </a>
    </div>
  </div>
  <div className="box box3 card">
    <div className="container">
        <a href="/mobile-apps/automated-testing/appium/quickstart/"> <img src={useBaseUrl('img/integrations/logo-appium.webp')} alt=" logo" width="40" />
        <h3>Appium</h3>
        </a>
    </div>
  </div>
  <div className="box box4 card">
    <div className="container">
        <a href="/mobile-apps/automated-testing/espresso-xcuitest/xcuitest/"> <img src={useBaseUrl('img/integrations/logo-xctest-x2.webp')} alt=" logo" width="40" />
        <h3>XCUITest</h3>
        </a>
    </div>
  </div>
  <div className="box box5 card">
    <div className="container">
        <a href="/web-apps/automated-testing/cypress/quickstart/"> <img src={useBaseUrl('img/integrations/cypress-1024x553.webp')} alt=" logo" width="40" />
        <h3>Cypress</h3>
        </a>
    </div>
  </div>
  <div className="box box6 card">
    <div className="container">
        <a href="/web-apps/automated-testing/testcafe/quickstart/"> <img src={useBaseUrl('img/integrations/testcafe-twitter-card-icon.webp')} alt=" logo" width="40" />
        <h3>TestCafe</h3>
        </a>
    </div>
  </div>
  <div className="box box7 card">
    <div className="container">
        <a href="/web-apps/automated-testing/playwright/quickstart/"> <img src={useBaseUrl('img/integrations/logo-playwright.webp')} alt=" logo" width="40" />
        <h3>Playwright</h3>
        </a>
    </div>
  </div>
</div>

## Test Reporting and Management

<div className="box-wrapper" markdown="1">
  <div className="box box1 card">
    <div className="container">
        <a href="https://reportportal.io/docs/plugins/SauceLabs/"> <img src={useBaseUrl('img/integrations/epam.png')} alt="EPAM logo" width="60" />
        <h3>ReportPortal</h3>
        </a>
    </div>
  </div>
  <div className="box box2 card">
    <div className="container">
        <a href="https://docs.testmo.com/integrations/automation/saucelabs"> <img src={useBaseUrl('img/integrations/testmo.png')} alt="Testmo logo" width="45" />
        <h3>Testmo</h3>
        </a>
    </div>
  </div>
  <div className="box box3 card">
    <div className="container">
        <a href="https://zebrunner.com/documentation/integrations/saucelabs/"> <img src={useBaseUrl('img/integrations/zebrunner.png')} alt="Zebrunner logo" width="50" />
        <h3>Zebrunner</h3>
        </a>
    </div>
  </div>
</div>

## Issue Tracking and Notifications

Create Jira tickets from your test results, and send test result notifications to your Slack channels.

<div className="box-wrapper" markdown="1">
  <div className="box box1 card">
    <div className="container">
        <a href="/basics/integrations/jira/"> <img src={useBaseUrl('img/integrations/jira.png')} alt="Jira logo" width="50" />
        <h3>Jira (Beta)</h3>
        </a>
    </div>
  </div>
  <div className="box box2 card">
    <div className="container">
        <a href="/basics/integrations/slack/"> <img src={useBaseUrl('img/integrations/slack.svg')} alt="Slack logo" width="50" />
        <h3>Slack (Beta)</h3>
        </a>
    </div>
  </div>
</div>

## Webhooks

Push test result events from Sauce Labs to any endpoint as they become available, instead of polling for updates.

<div className="box-wrapper" markdown="1">
  <div className="box box1 card">
    <div className="container">
        <a href="/basics/integrations/webhooks/"> <img src={useBaseUrl('img/integrations/saucelabs-mark.svg')} alt="Sauce Labs logo" width="50" />
        <h3>Sauce Labs Webhooks</h3>
        </a>
    </div>
  </div>
</div>

## Test Enhancements

<div className="box-wrapper" markdown="1">
  <div className="box box1 card">
    <div className="container">
        <a href="https://mailosaur.com/docs/"> <img src={useBaseUrl('img/integrations/mailosaur.png')} alt="Mailosaur logo" width="50" />
        <h3>Mailosaur</h3>
        </a>
    </div>
  </div>
  <div className="box box2 card">
    <div className="container">
        <a href="https://read.bespoken.io/"> <img src={useBaseUrl('img/integrations/bespoken.png')} alt="Bespoken logo" width="50"/>
        <h3>Bespoken</h3>
        </a>
    </div>
  </div>
</div>

## Test Data Management

<div className="box-wrapper" markdown="1">
  <div className="box box1 card">
    <div className="container">
        <a href="https://www.genrocket.com/test-automation-for-continuous-delivery/"> <img src={useBaseUrl('img/integrations/genrocket.png')} alt="GenRocket logo" width="50" />
        <h3>GenRocket</h3>
        </a>
    </div>
  </div>
  <div className="box box2 card">
    <div className="container">
        <a href="https://www.k2view.com/test-data-management-whitepaper"> <img src={useBaseUrl('img/integrations/k2view.png')} alt="K2View logo" width="50" />
        <h3>K2View</h3>
        </a>
    </div>
  </div>
</div>

## Low-code/No-code/Model-based Test Case Generation

<div className="box-wrapper" markdown="1">
  <div className="box box1 card">
    <div className="container">
        <a href="/basics/integrations/eggplant/"> <img src={useBaseUrl('img/integrations/eggplant.png')} alt="Keysight logo" width="50" />
        <h3>Keysight Eggplant</h3>
        </a>
    </div>
  </div>
  <div className="box box2 card">
    <div className="container">
        <a href="/basics/integrations/tosca/"> <img src={useBaseUrl('img/integrations/tosca.png')} alt="Tricentis logo" width="50" />
        <h3>Tricentis Tosca</h3>
        </a>
    </div>
  </div>
  <div className="box box3 card">
    <div className="container">
        <a href="/basics/integrations/uipath"> <img src={useBaseUrl('img/integrations/uipath.png')} alt="UiPath logo" width="50" />
        <h3>UiPath Test Suite</h3>
        </a>
    </div>
  </div>
  <div className="box box4 card">
    <div className="container">
        <a href="https://curiositysoftware.ie/"> <img src={useBaseUrl('img/integrations/curiosity.png')} alt="Curiosity logo" width="50" />
        <h3>Curiosity.io</h3>
        </a>
    </div>
  </div>
  <div className="box box5 card">
    <div className="container">
        <a href="https://webomates.com/"> <img src={useBaseUrl('img/integrations/webomates.png')} alt="Webomates logo" width="50" />
        <h3>Webomates</h3>
        </a>
    </div>
  </div>
  <div className="box box6 card">
    <div className="container">
        <a href="https://testsigma.com/"> <img src={useBaseUrl('img/integrations/testsigma.png')} alt="TestSigma logo" width="50" />
        <h3>TestSigma</h3>
        </a>
    </div>
  </div>
  <div className="box box7 card">
    <div className="container">
        <a href="https://www.qmetry.com/"> <img src={useBaseUrl('img/integrations/qmetry.png')} alt="QMetry logo" width="50" />
      <h3>QMetry</h3>
        </a>
    </div>
  </div>
  <div className="box box8 card">
    <div className="container">
        <a href="https://selenium-toolkit.com/"> <img src={useBaseUrl('img/integrations/selenium-toolkit.png')} alt="Selenium Consulting logo" width="50" />
        <h3>Selenium Toolkit</h3>
        </a>
    </div>
  </div>
</div>

## API Management and Testing

<div className="box-wrapper" markdown="1">
  <div className="box box1 card">
    <div className="container">
    <a href="https://www.tibco.com/resources"> <img src={useBaseUrl('img/integrations/tibco.png')} alt="TIBCO logo" width="50" /><h3>TIBCO</h3></a>
    </div>
  </div>
</div>
