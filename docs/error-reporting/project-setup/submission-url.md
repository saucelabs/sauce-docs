---
id: submission-url







title: Create and Manage API Tokens
sidebar_label: Create and Manage API Tokens
description: Create API tokens with the capabilities you need, manage them from Project settings, and use them to build submission URLs for your Error Reporting project.
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import useBaseUrl from '@docusaurus/useBaseUrl';

API tokens authenticate requests to your Error Reporting project. SDKs, crash reporters, and build tools use a token in a submission URL to send errors and symbols. Scripts, CI jobs, and the [Error Reporting MCP server](/error-reporting/mcp/set-up-error-reporting-mcp/) use a token to read and query data.

Each token belongs to a single project and has one or more capabilities. A token can only do what its capabilities allow.

## Token Capabilities

| Capability | What it allows |
| --- | --- |
| `error:post` | Submit errors and crash dumps. |
| `symbol:post` | Upload symbols and source maps. |
| `object:get` | Fetch individual errors and their attachments. |
| `query:post` | Run queries, such as listing errors or crash groups. |
| `sync:post` | Submit synchronously. Required for [submission buckets](/error-reporting/advanced/submission-buckets/) and [synchronous submissions](/error-reporting/advanced/sync-submissions/). |

:::tip
Give each token only the capabilities it needs, and create a separate token for each tool. For example, a token in your app only needs `error:post`, and a token in your build pipeline only needs `symbol:post`.
:::

## Prerequisites

- An Error Reporting project.
- The Admin role on the project. For more information, see [Manage Project Access Control](/error-reporting/project-setup/access-control/).

## Create an API Token

**Step 1:** Open your project. In the upper-right corner, click your profile icon, and then select **Project Settings & Docs**.

**Step 2:** Check that the breadcrumb shows the project you want the token for. In the left menu, under **Project**, click **API tokens**, and then click **New**.

**Step 3:** In the **Create a new submission token** dialog, enter a description that says what the token is for, such as `CI symbol upload`. Then select the capabilities the token needs. For what each capability allows, see [Token Capabilities](#token-capabilities).

<img src={useBaseUrl('img/error-reporting/project-settings/api-tokens/api-tokens-capabilities.png')} alt="Create a new submission token dialog with a description and the capabilities error:post, symbol:post, and query:post selected" width="600" />

:::note
The dialog is titled **Create a new submission token**. Because you opened it from the **API tokens** page, it creates an API token.
:::

**Step 4:** Click **Create**.

<img src={useBaseUrl('img/error-reporting/project-settings/api-tokens/api-tokens-create.png')} alt="Create button in the Create a new submission token dialog" width="600" />

**Step 5:** The new token appears in the **API tokens** table. Copy the token value and store it securely.

<img src={useBaseUrl('img/error-reporting/project-settings/api-tokens/api-tokens-list.png')} alt="API tokens table with the Token, Owner, Description, and Capabilities columns" />

## Manage Your API Tokens

The **API tokens** table lists every token in the project.

| # | Column | Description |
| --- | --- | --- |
| 1 | **Token** | The token value. |
| 2 | **Owner** | The user who owns the token: the user who created it, unless someone transferred ownership. |
| 3 | **Description** | The description of the token. Can be empty. |
| 4 | **Capabilities** | What the token can do, such as `symbol:post` or `object:get, query:post`. |

<img src={useBaseUrl('img/error-reporting/project-settings/api-tokens/api-tokens-table-columns.png')} alt="API tokens table with the Token, Owner, Description, and Capabilities columns numbered 1 to 4" />

Every row has a **&#8942;** (More options) menu at the end, with three actions:

| Action | What it does |
| --- | --- |
| **Edit** | Change the description and capabilities of the token. The token value stays the same. |
| **Delete** | Remove the token permanently. Any tool that still uses it can no longer send or read data. |
| **Transfer ownership** | Make another user the owner of the token. |

### Edit an API Token

Edit a token when a tool needs more or fewer capabilities. Because the token value doesn't change, you don't need to update the tools that use it.

**Step 1:** On the **API tokens** page, click the **&#8942;** (More options) menu at the end of the token's row.

<img src={useBaseUrl('img/error-reporting/project-settings/api-tokens/api-tokens-more-options.png')} alt="More options menu at the end of each row in the API tokens table" />

**Step 2:** Select **Edit**.

<img src={useBaseUrl('img/error-reporting/project-settings/api-tokens/api-tokens-edit.png')} alt="Edit option in the More options menu" />

**Step 3:** In the **Update API token** dialog, change the description or select and clear capabilities as needed. The **Token** field shows the token value, which you can't change. Then click **Update**.

<img src={useBaseUrl('img/error-reporting/project-settings/api-tokens/api-tokens-update.png')} alt="Update API token dialog with the Token, Description, and Capabilities fields and the Update button" width="600" />

:::caution
If you clear a capability that a tool relies on, that tool stops working. For example, if you clear `symbol:post` from the token in your build pipeline, symbol uploads fail.
:::

### Delete an API Token

Delete a token when no tool uses it anymore, or when it has been exposed.

**Step 1:** On the **API tokens** page, click the **&#8942;** (More options) menu at the end of the token's row, and then select **Delete**.

<img src={useBaseUrl('img/error-reporting/project-settings/api-tokens/api-tokens-delete.png')} alt="Delete option in the More options menu" />

**Step 2:** The confirmation dialog shows the description and value of the token. Check that it's the right token, and then click **Yes**.

<img src={useBaseUrl('img/error-reporting/project-settings/api-tokens/api-tokens-delete-confirm.png')} alt="Confirmation dialog asking whether to delete the token test-token, with the Yes button" width="600" />

The token is removed from the table and stops working right away. You can't restore a deleted token.

:::caution
If a token is exposed, for example in a public repository, delete it and create a new one. Then update every tool that used the old token.
:::

### Transfer Ownership of an API Token

Transfer a token to another user when its owner leaves the team or changes roles, so the token keeps a current owner.

**Step 1:** On the **API tokens** page, click the **&#8942;** (More options) menu at the end of the token's row, and then select **Transfer ownership**.

<img src={useBaseUrl('img/error-reporting/project-settings/api-tokens/api-tokens-transfer.png')} alt="Transfer ownership option in the More options menu" />

**Step 2:** The **Transfer ownership** dialog shows the current owner. Click the **New owner** field, and then select the new owner from the list of users in your instance. You can also type in the field to filter the list.

<img src={useBaseUrl('img/error-reporting/project-settings/api-tokens/api-tokens-transfer-dialog.png')} alt="Transfer ownership dialog with the New owner field and the list of users" />

The token value and capabilities stay the same. The new owner appears in the **Owner** column.

## Build a Submission URL

SDKs and crash reporters send data to a submission URL that includes your API token. The URL format depends on where your instance runs.

<Tabs
  defaultValue="hosted"
  values={[
    {label: 'Hosted', value: 'hosted'},
    {label: 'On-premises', value: 'onprem'},
  ]}>

<TabItem value="hosted">

```text
https://submit.backtrace.io/<subdomain>/<token>/<format>
```

</TabItem>
<TabItem value="onprem">

```text
https://<onpremHost>/api/post?format=<format>&token=<token>
```

</TabItem>
</Tabs>

| Parameter | Description |
| --- | --- |
| `subdomain` | The subdomain of your instance. For `https://example.sp.backtrace.io`, the subdomain is `example`. |
| `onpremHost` | The hostname of your on-premises instance. |
| `token` | An API token with the capabilities the submission needs, such as `error:post` for errors or `symbol:post` for symbols. |
| `format` | The format of the data you send, such as `json` or `minidump`. For all formats, see [Supported Format Types](/dev/api/error-reporting/#supported-format-types). |

Each integration guide shows the exact submission URL for that platform. For example, see [Android](/error-reporting/platform-integrations/android/setup/) or [Minidump](/error-reporting/platform-integrations/minidump/).

## Related Topics

- [Error Reporting API](/dev/api/error-reporting/)
- [Generate Symbol Access Token](/error-reporting/symbols/symbol-access-token/)
- [Set Up the Error Reporting MCP Server](/error-reporting/mcp/set-up-error-reporting-mcp/)
