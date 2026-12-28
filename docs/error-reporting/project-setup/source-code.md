---
id: source-code
title: Manage Source Code Repositories
sidebar_label: Manage Source Code Repositories
description: Connect your Git repositories and Perforce servers to an Error Reporting project so the Debugger shows the source code for each frame of a stack trace.
---

import useBaseUrl from '@docusaurus/useBaseUrl';

When you connect your source code to a project, the Debugger shows the code for each frame of a stack trace, next to the error. You can see the exact line that failed without leaving Error Reporting.

## Supported Source Control Systems

- **Git:** Cloud or on-premises Git servers that you can reach over HTTP or HTTPS, such as GitHub.
- **Perforce Helix:** Perforce servers that you can reach with the `p4` command-line utility.

:::note
If your Error Reporting instance or your source code runs on premises, you might need to deploy the `backtrace-source-control` service. Contact [Sauce Labs Support](https://support.saucelabs.com/) for help.
:::

## Prerequisites

- The Admin role on the project. Without it, you can't use **Add a repository** or **Add a rule**. For more information, see [Manage Project Access Control](/error-reporting/project-setup/access-control/).
- The URL and credentials for each repository. You might need to get these from the admin of your source control system.

## Open the Source Code Settings

**Step 1:** Open your project. In the upper-right corner, click your profile icon, and then select **Project Settings & Docs**.

**Step 2:** In the left menu, under **Workflow**, click **Source code**.

<img src={useBaseUrl('img/error-reporting/project-settings/source-code/source-code-menu.png')} alt="Source code option under Workflow in the left menu of Project settings" />

The **Source code** page has two sections, **Repositories** and **Git rules**:

| # | Item | Description |
| --- | --- | --- |
| 1 | **Add a repository** | Adds a Git repository or a Perforce server to the project. If you don't have the Admin role, this option is unavailable and a message says that Admin privileges are required. |
| 2 | Repository card | One card for each repository, with its name, status, URL, and revisions. A green check mark means that Error Reporting connected to the repository. Click the **&#8942;** (More options) menu on the card to change the repository. |
| 3 | **Add a rule** | Adds a rule that tells Error Reporting which repository to use for certain frames. Also requires the Admin role. |
| 4 | Rules list | Your Git rules. If you have no rules, Error Reporting checks all repositories for matching source code. |

<img src={useBaseUrl('img/error-reporting/project-settings/source-code/source-code-page.png')} alt="Source code page with the Add a repository button, a repository card, the Add a rule button, and the rules list numbered 1 to 4" />

## Add a Git Repository

**Step 1:** On the **Source code** page, click **Add a repository**, and then choose a Git repository.

<img src={useBaseUrl('img/error-reporting/project-settings/source-code/source-code-add-repository.png')} alt="Add a repository button on the Source code page" />

**Step 2:** Enter the details of the repository, and then save it.

| Field | Description |
| --- | --- |
| **Name** | A name for the repository in Error Reporting. |
| **URL** | The HTTP or HTTPS URL of the repository, such as `https://github.com/<org>/<repo>`. |
| **Credentials** | How Error Reporting signs in to the repository: none for a public repository, a username and password, or a token. |
| **Revisions** | The revisions to search, in order. See [Choose Revisions](#choose-revisions). |
| **Submodules** | Select **Automatically clone submodules** if the repository uses Git submodules. |

Error Reporting tests the URL and credentials, and then clones the repository. Cloning a large repository can take a few minutes. When it's done, the repository card shows a green check mark.

### Choose Revisions

Error Reporting checks each revision in turn until it finds the source code. A revision can be a branch name, a tag, or a short or long SHA-1 hash. If you don't add any revisions, Error Reporting checks the `main` branch only.

To use a value from the error in a revision, put the attribute name in braces, such as `{version}`. For example, if an error has `version` set to `1.15`, then `release/{version}` becomes `release/1.15`.

Examples:

```text
release/{application}/{version}
release/{version}
{commit}
729e0d9a
main
```

## Edit a Git Repository

**Step 1:** On the repository card, click the **&#8942;** (More options) menu, and then select **Edit**.

<img src={useBaseUrl('img/error-reporting/project-settings/source-code/source-code-more-options.png')} alt="More options menu on the repository card" />

**Step 2:** In the **Edit repository** dialog, change the settings you need, and then click **Update**.

| # | Field | Description |
| --- | --- | --- |
| 1 | **Name** | The name of the repository in Error Reporting. |
| 2 | **URL** | The HTTP or HTTPS URL of the repository. |
| 3 | **Edit credentials** | Change the username and password or the token that Error Reporting uses to sign in to the repository. |
| 4 | **Revisions** | The revisions to search, in order. Click **Add** to add another revision. |
| 5 | **Submodules** | Select **Automatically clone submodules** to clone the repository's Git submodules too. |
| 6 | **Update** | Saves your changes. |

<img src={useBaseUrl('img/error-reporting/project-settings/source-code/source-code-edit-repository.png')} alt="Edit repository dialog with the Name, URL, Edit credentials, Revisions, Submodules, and Update options numbered 1 to 6" />

## Import Git Submodules

If your repository uses Git submodules, you can choose which ones to import. The **Select submodules to import** dialog lists the submodules that Error Reporting found in the repository.

| # | Option | Description |
| --- | --- | --- |
| 1 | **Change revision** | Look for submodules in a different revision. Use this if the list shows **No submodules found**, or doesn't show the submodules you expected. |
| 2 | **Add submodules** | Imports the submodules you selected. |

<img src={useBaseUrl('img/error-reporting/project-settings/source-code/source-code-submodules.png')} alt="Select submodules to import dialog with the Change revision and Add submodules buttons numbered 1 and 2" />

## Add a Perforce Server

**Step 1:** On the **Source code** page, click **Add a repository**, and then choose a Perforce server.

<img src={useBaseUrl('img/error-reporting/project-settings/source-code/source-code-add-repository.png')} alt="Add a repository button on the Source code page" />

**Step 2:** In the **Add Perforce server** dialog, enter the details of the server, and then click **Create**.

| # | Field | Description |
| --- | --- | --- |
| 1 | **Name** | A name for the server in Error Reporting. |
| 2 | **Host** | The host name of your Perforce server. |
| 3 | **Port** | The port of your Perforce server. The default is `1666`. |
| 4 | **Username** | The Perforce user that Error Reporting signs in as. |
| 5 | **Password (optional)** | The password for that user. |
| 6 | **Source code paths** | The depot paths to search, in order. Use the up and down arrows to change the order. |
| 7 | **Add path** | Adds another depot path. |
| 8 | **Create** | Adds the server. Available after you fill in the required fields. |

<img src={useBaseUrl('img/error-reporting/project-settings/source-code/source-code-perforce.png')} alt="Add Perforce server dialog with the Name, Host, Port, Username, Password, Source code paths, Add path, and Create options numbered 1 to 8" />

As with Git revisions, you can use an attribute in braces in a depot path. For example, if an error has `version` set to `1.15`, then `//depot/releases/{version}/` becomes `//depot/releases/1.15/`.

Examples:

```text
//depot/project/release/{version}
//depot/project/main/
//depot/project/develop/
```

## Add Git Rules

By default, Error Reporting checks every repository for matching source code. If the Debugger shows code from the wrong repository, add a rule. Rules run first, before Error Reporting checks the other repositories. If no rule matches, Error Reporting checks every repository.

A rule says: if an attribute, filename, function name, or object name matches a value, then use or skip a specific repository. For example: if the module name matches the regular expression `libc.*so`, then use the `glibc` repository.

**Step 1:** On the **Source code** page, under **Git rules**, click **Add a rule**.

<img src={useBaseUrl('img/error-reporting/project-settings/source-code/source-code-add-rule.png')} alt="Add a rule button under Git rules on the Source code page" />

**Step 2:** Choose what to match, enter the value, and choose the repository to use or skip.

<img src={useBaseUrl('img/error-reporting/project-settings/source-code-rules.webp')} alt="Source code rule that uses the glibc repository for modules that match libc.*so" />

## View Source Code in the Debugger

After a repository is connected, the Debugger shows a **Source** tab for every error in the project. Select a frame to see its code. The tab shows the filename and path, the repository and revision the code came from, and the date of that revision.

<img src={useBaseUrl('img/error-reporting/project-settings/debug-source.webp')} alt="Source tab in the Debugger with the code for the selected frame" />

From the **Source** tab, you can:

- Move up and down through the file.
- Jump back to the highlighted line.
- Show when each line was committed, who committed it, and the commit hash.

If a frame shows **Not enough information to locate source code**, the frame doesn't have enough information to find its file, or the file isn't in any of your repositories.

## Related Topics

- [Debug](/error-reporting/web-console/debug/)
- [Upload Symbols to Your Project](/error-reporting/symbols/upload-symbols-to-project/)
