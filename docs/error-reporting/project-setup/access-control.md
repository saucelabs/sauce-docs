---
id: access-control
title: Manage Project Access Control
sidebar_label: Manage Project Access Control
description: Limit access to an Error Reporting project to specific users and teams, and give each one the Guest, Member, or Admin role.
---

import useBaseUrl from '@docusaurus/useBaseUrl';

By default, every user in your Error Reporting instance can open every project. Use access control to limit a project to specific users and teams, and to choose what each one can do in it.

## Project Roles

| Role | What it allows |
| --- | --- |
| **Guest** | Read-only access. Can search and view all errors in the project. |
| **Member** | Can work with errors: assign them, comment, add tags, link them to Jira tickets, and more. |
| **Admin** | Everything a Member can do, plus manage the project and its users. |

:::note
As soon as you add a team or user, only the teams and users on the list, plus universe administrators, can open the project.
:::

## Prerequisites

- The Admin role on the project.
- The teams and users you want to add must already exist in your instance. For more information, see [Account Management](/error-reporting/org-settings/user-mgmnt/) and [Team Management](/error-reporting/org-settings/team-mgmnt/).

## Open the Access Control Settings

**Step 1:** Open your project. In the upper-right corner, click your profile icon, and then select **Project Settings & Docs**.

**Step 2:** In the left menu, click **Access control**.

| # | Item | Description |
| --- | --- | --- |
| 1 | **Go to universe settings** | Opens Universe settings, where universe administrators can view and configure teams for all projects. |
| 2 | **Add a new team or user** | Adds a team or user to the project and sets their role. |
| 3 | Access list | The teams and users who can open the project, with their roles. If the list is empty, the page shows **There are currently no specified teams or users**, and every member of your instance can open the project. |

<img src={useBaseUrl('img/error-reporting/project-settings/access-control/access-control-page.png')} alt="Access control page with the Go to universe settings link, the Add a new team or user button, and the access list numbered 1 to 3" />

## Add a Team or User

**Step 1:** On the **Access control** page, click **Add a new team or user**.

<img src={useBaseUrl('img/error-reporting/project-settings/access-control/access-control-add-button.png')} alt="Add a new team or user button on the Access control page" />

**Step 2:** In the **Add new team or user to project** dialog, set the following, and then add the team or user to the project.

| # | Field | Description |
| --- | --- | --- |
| 1 | **Type** | Select **Team** or **User**. |
| 2 | **Team** or **User** | The team or user to add. The field name changes with the type you selected. |
| 3 | **Role** | The level of access: **guest: read-only access**, **member: can interact within project**, or **admin: can manage project**. For details, see [Project Roles](#project-roles). |

<img src={useBaseUrl('img/error-reporting/project-settings/access-control/access-control-add.png')} alt="Add new team or user to project dialog with the Type, Team, and Role fields numbered 1 to 3" width="450" />

The team or user now appears in the access list with the role you chose.

## Related Topics

- [Account Management](/error-reporting/org-settings/user-mgmnt/)
- [Team Management](/error-reporting/org-settings/team-mgmnt/)
- [Manage Your Projects](/error-reporting/org-settings/project-management/)
