---
id: api-reference
title: API Reference (v3)
sidebar_label: Mobile App Distribution
description: Authenticate, paginate and call the Mobile App Distribution REST API v3 endpoints for apps, builds, teams, testers and more.
---

import useBaseUrl from '@docusaurus/useBaseUrl';

export const M = ({children}) => {
  const colors = {
    GET: '#3b82f6',
    POST: '#22a06b',
    PUT: '#f59e0b',
    PATCH: '#f59e0b',
    DELETE: '#ef4444',
  };
  return (
    <span
      style={{
        background: colors[children] || '#6b7280',
        color: '#fff',
        padding: '0.15em 0.55em',
        borderRadius: '4px',
        fontSize: '0.78em',
        fontWeight: 700,
        fontFamily: 'var(--ifm-font-family-monospace)',
        letterSpacing: '0.03em',
        whiteSpace: 'nowrap',
        verticalAlign: 'middle',
      }}
    >
      {children}
    </span>
  );
};

Use the REST API to integrate app distribution into your CI/CD pipeline.

Migrating from TestFairy? See [Legacy API (v1)](/app-distribution/developer/legacy-api-v1) and the [API Migration Guide](/app-distribution/developer/api-migration-guide).

## Authentication

All API requests require authentication via one of the following methods:

| Method | Example |
| --- | --- |
| `X-API-Key` header | `curl -H "X-API-Key: YOUR_KEY" ...` |
| `Bearer` token | `curl -H "Authorization: Bearer TOKEN" ...` |
| `api_key` form parameter | `curl -F api_key=YOUR_KEY ...` |
| HTTP Basic (`email:apiKey`) | `curl -u you@example.com:YOUR_KEY ...` |
| OIDC | `curl -H "Authorization: Bearer JWT" -H "X-OIDC-Config-Key: CONFIG_KEY" ...` |

Find your API key by clicking the key icon in the top navigation bar. You can exchange it for a short-lived Bearer token via `POST /api/v3/auth/token`.

## Pagination

All list endpoints support pagination via query parameters:

| Parameter | Default | Description |
| --- | --- | --- |
| `page` | 1 | Page number |
| `per_page` | 25 | Results per page (max: 100) |

Larger `per_page` values are capped at 100, except on `/api/v3/audits`, which returns a validation error instead.

Paginated responses include a `pagination` object. The list key matches the resource - `projects`, `builds`, `teams`, `testers`, `groups`, `webhooks`, or `audits`:

```json
{
  "projects": [...],
  "pagination": {
    "page": 1,
    "per_page": 25,
    "total": 142,
    "total_pages": 6
  }
}
```

## Endpoints

### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| <M>POST</M> | `/api/v3/auth/token` | Exchange API key for a 1-hour Bearer token |

### Apps

| Method | Endpoint | Description |
| --- | --- | --- |
| <M>GET</M> | `/api/v3/projects` | List all apps (paginated) |
| <M>GET</M> | `/api/v3/projects/{id}` | Get an app |
| <M>GET</M> | `/api/v3/projects/{id}/landing-page` | Get an app's landing page settings |
| <M>POST</M> | `/api/v3/projects` | Create an app |
| <M>PUT</M> | `/api/v3/projects/{id}` | Update an app |
| <M>DELETE</M> | `/api/v3/projects/{id}` | Delete an app (admin) |
| <M>GET</M> | `/api/v3/projects/{id}/testers` | List testers assigned to an app (direct + via groups, deduped) |
| <M>POST</M> | `/api/v3/projects/{id}/copy` | Copy an app |

#### Landing Page Settings

`GET /api/v3/projects/{id}/landing-page` returns an app's landing page settings, the build the landing page serves, and what the caller may do. It is read-only, and available to anyone who can get the app with `GET /api/v3/projects/{id}`.

```bash
curl https://your-org.testfairy.com/api/v3/projects/$PROJECT_ID/landing-page \
  -H "X-API-Key: $API_KEY"
```

```json
{
  "landing_page": {
    "enabled": true,
    "landing_page_slug": "acme-shop",
    "landing_page_url": "https://your-org.testfairy.com/install/acme-shop",
    "landing_page_mode": "closed",
    "app_description": "Internal beta of the Acme Shop app.",
    "include_release_notes": true,
    "custom_css": null,
    "pinned_build_version_id": null,
    "shown_build_id": 4567,
    "latest_build_id": 4567,
    "build_count": 14
  },
  "project": {
    "id": 123,
    "name": "Acme Shop",
    "package_name": "com.acme.shop",
    "icon_url": "https://your-org.testfairy.com/install/0123456789abcdef/icon",
    "has_installable_build": true
  },
  "permissions": {
    "can_read": true,
    "can_write": true
  }
}
```

| Field | Description |
| --- | --- |
| `landing_page.enabled` | Whether the landing page is switched on. `true` for an app with no saved settings |
| `landing_page.landing_page_slug` | The custom URL alias, or `null` if none is set |
| `landing_page.landing_page_url` | The landing page URL for the alias, on your organization's host whatever host the request was sent to. `null` if no alias is set |
| `landing_page.landing_page_mode` | `open` or `closed`: the mode visitors get. It is `closed` when **Require login before download** is on, or when an ad-hoc iOS app is kept closed, whatever was saved |
| `landing_page.app_description` | The app description shown on the page, or `null` |
| `landing_page.include_release_notes` | Whether the page shows release notes |
| `landing_page.custom_css` | The custom CSS of the page, or `null` |
| `landing_page.pinned_build_version_id` | The build pinned in the landing page settings. `null` when no build is pinned or the pinned build was deleted |
| `landing_page.shown_build_id` | The build the page serves: the pinned build, otherwise the newest build that can be installed, otherwise the newest build. `null` when the app has no builds or the pinned build was deleted |
| `landing_page.latest_build_id` | The most recently uploaded build. Re-uploading an existing version counts as a new upload; if two builds were uploaded at the same time, the one with the higher ID. `null` when the app has no builds |
| `landing_page.build_count` | Number of builds. Equals `pagination.total` of `GET /api/v3/projects/{id}/builds` |
| `project.id`, `project.name`, `project.package_name` | The same values as `GET /api/v3/projects/{id}` |
| `project.icon_url` | The icon of the latest build, or `null` when the app has no builds |
| `project.has_installable_build` | Whether the app has at least one build that can be installed |
| `permissions.can_read` | Always `true` in a successful response |
| `permissions.can_write` | Whether the caller may change the landing page settings |

The build IDs, `build_count` and `has_installable_build` cover only the builds the caller has access to. A tester gets `null` for a build they were not given access to.

An app that doesn't exist, or that the caller can't see, returns `404 {"error": "Project not found."}`.

### Builds

| Method | Endpoint | Description |
| --- | --- | --- |
| <M>GET</M> | `/api/v3/projects/{projectId}/builds` | List builds for an app (paginated) |
| <M>GET</M> | `/api/v3/builds/{id}` | Get a build |
| <M>POST</M> | `/api/v3/builds/upload` | Upload a new build (multipart/form-data) |
| <M>PUT</M> | `/api/v3/builds/{id}` | Update release notes, tags, and the app's landing page visibility and URL alias |
| <M>GET</M> | `/api/v3/builds/{id}/download` | Get pre-signed download URL. If storage isn't configured, returns the install-page URL instead. |
| <M>DELETE</M> | `/api/v3/builds/{id}` | Delete a build (admin) |
| <M>POST</M> | `/api/v3/builds/{id}/copy` | Duplicate a build within the same app (references the same file) |
| <M>POST</M> | `/api/v3/builds/{id}/notify-testers` | Queue the new-build email to testers. Returns `202 {"status":"queued"}`, or `409` if the build isn't distributable. Requires admin rights on the app. |
| <M>GET</M> | `/api/v3/builds/{id}/symbols/download` | Get a download URL for the build's symbols file |

#### Upload Parameters

`POST /api/v3/builds/upload` takes `multipart/form-data`:

| Parameter | Required | Default | Description |
| --- | --- | --- | --- |
| `file` | Yes | — | The build file itself (`.apk`, `.aab`, `.ipa`, or `.zip`), sent as a multipart **file** part, not a text field. A URL or path in a text field is rejected with `400 {"error": "file is required."}` |
| `project_id` | See note | — | ID of the app to upload to. When set, `team_id` is ignored |
| `team_id` | See note | — | ID of the team to upload to. Required unless `project_id` is given. The build goes to that team's existing app for the package name, or a new app is created there |
| `folder` | No | None | Folder name. Scopes the package-name lookup and is applied to an auto-created app |
| `groups` | No | Unchanged | Comma-separated tester group names or IDs to grant every build of the app to. Replaces existing app-level grants; omit to leave grants unchanged, or send `none` to remove all app-level grants. Build-level grants from `build_groups` are not affected. Names that don't resolve are returned in `invalid_groups`. If none resolve, grants are left unchanged; if some do, only those are applied, so a misspelled group loses its access. Does not send email on its own (see `notify`). |
| `build_groups` | No | Unchanged | Comma-separated tester group names or IDs to grant access to this build only. Adds to existing grants; a group not listed keeps its access, and omitting the parameter changes nothing. A group that already has app-level access is still granted this build, so it keeps the build if that app-level grant is later removed. Send `none` (case-insensitive, as the only value) to remove this build's own grants; app-level grants from `groups` stay. Names that don't resolve are returned in `invalid_build_groups`. Independent of `groups` and `notify`. Ignored for multi-app zip uploads. Replaces legacy `testers_groups`, `testers-groups` and `invitation_groups` |
| `landing_page_mode` | No | Unchanged | Landing page visibility: `open` or `closed` |
| `landing_page_slug` | No | Unchanged | URL alias for the app's landing page. 6-63 characters: letters, digits, dot, hyphen, or underscore, not starting or ending with a separator. Returns `409` if the alias is already used by another app |
| `notify` | No | `off` | Set to `on` (or `1`) to email the app's tester groups about the new build. Granting groups does not notify them on its own. Ignored for builds that can't be installed (for example, generic files) |
| `release_notes` | No | None | Release notes for the build |
| `symbols_file` | No | None | Debug symbols to attach (iOS dSYM or Android mapping file). Best-effort: an invalid symbols file never fails the upload. |
| `sync_to_saucelabs` | No | `off` | Set to `on` to also copy the build to Sauce Labs App Storage. Requires a Sauce Labs connection on the organization |
| `version` | No | Detected from the file | Override the version string |
| `version_code` | No | Detected from the file | Override the version code |

Provide either `project_id` or `team_id`.

:::note
iOS apps signed with an ad-hoc or development certificate are closed beta unless your organization turns on **Allow ad-hoc apps to be open beta** in [Organization Settings](/app-distribution/settings/organization#security). Without that setting, `landing_page_mode=open` is ignored for these apps, and the upload still succeeds. A landing page that an upload creates for such an app starts closed; send `landing_page_mode=open` to open it after the setting is on. If **Require login before download** is on, every app is closed beta, whatever `landing_page_mode` says.
:::

```bash
curl -X POST https://your-org.testfairy.com/api/v3/builds/upload \
  -H "X-API-Key: $API_KEY" \
  -F project_id=$PROJECT_ID \
  -F file=@app-release.apk \
  -F notify=on
```

:::note
The API does not fetch builds from a URL. Download the file first (for example from your own S3 bucket), then send its contents as the `file` part.
:::

#### Update Parameters

`PUT /api/v3/builds/{id}` takes a JSON body. Omitted fields are left unchanged. Testers can't update builds (`403`).

| Parameter | Type | Description |
| --- | --- | --- |
| `release_notes` | string | Release notes for the build |
| `tags` | array of strings | Replaces the build's tags |
| `landing_page_mode` | string | Landing page visibility for the build's app: `open` or `closed`. Any other value returns `400` |
| `landing_page_slug` | string | URL alias for the app's landing page, same rules as on upload. Also accepted as `community_token`. Returns `400` if invalid, `409` if another app already uses it |

```bash
curl -X PUT https://your-org.testfairy.com/api/v3/builds/$BUILD_ID \
  -H "X-API-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"release_notes": "Bug fixes", "landing_page_mode": "closed"}'
```

`landing_page_mode` and `landing_page_slug` change the whole app, not just this build. The ad-hoc rules in the upload note above apply to this endpoint too: without **Allow ad-hoc apps to be open beta**, `open` is ignored for ad-hoc apps and the request still succeeds.

### Teams

| Method | Endpoint | Description |
| --- | --- | --- |
| <M>GET</M> | `/api/v3/teams` | List all teams (paginated) |
| <M>GET</M> | `/api/v3/teams/{id}` | Get a team |
| <M>POST</M> | `/api/v3/teams` | Create a team (admin) |
| <M>PUT</M> | `/api/v3/teams/{id}` | Update a team (admin) |
| <M>DELETE</M> | `/api/v3/teams/{id}` | Delete a team (admin) |

### Testers

| Method | Endpoint | Description |
| --- | --- | --- |
| <M>GET</M> | `/api/v3/testers` | List testers (paginated, searchable) |
| <M>GET</M> | `/api/v3/testers/{id}` | Get a tester |
| <M>POST</M> | `/api/v3/testers` | Invite a tester by email (admin). Only the Tester role can be created via the API. |
| <M>DELETE</M> | `/api/v3/testers/{id}` | Remove a tester (admin) |
| <M>POST</M> | `/api/v3/testers/{id}/block` | Block a tester (admin) |
| <M>DELETE</M> | `/api/v3/testers/{id}/block` | Unblock a tester (admin) |

### Groups

| Method | Endpoint | Description |
| --- | --- | --- |
| <M>GET</M> | `/api/v3/groups` | List all groups (paginated) |
| <M>GET</M> | `/api/v3/groups/{id}` | Get a group with testers and apps |
| <M>POST</M> | `/api/v3/groups` | Create a group (admin) |
| <M>PUT</M> | `/api/v3/groups/{id}` | Update a group (admin) |
| <M>DELETE</M> | `/api/v3/groups/{id}` | Delete a group (admin) |
| <M>POST</M> | `/api/v3/groups/{id}/testers` | Add tester to group (admin) |
| <M>DELETE</M> | `/api/v3/groups/{id}/testers/{userId}` | Remove tester from group (admin) |
| <M>GET</M> | `/api/v3/groups/{id}/testers` | List testers in a group (paginated) |
| <M>GET</M> | `/api/v3/groups/{id}/projects` | List apps the group has access to (paginated) |

### Webhooks

| Method | Endpoint | Description |
| --- | --- | --- |
| <M>GET</M> | `/api/v3/webhooks` | List all webhooks (paginated) |
| <M>GET</M> | `/api/v3/webhooks/{id}` | Get a webhook |
| <M>POST</M> | `/api/v3/webhooks` | Create a webhook (admin) |
| <M>PUT</M> | `/api/v3/webhooks/{id}` | Update a webhook (admin) |
| <M>DELETE</M> | `/api/v3/webhooks/{id}` | Delete a webhook (admin) |

### Settings

| Method | Endpoint | Description |
| --- | --- | --- |
| <M>GET</M> | `/api/v3/settings/oidc` | Get the organization's OIDC configuration (admin) |
| <M>POST</M> | `/api/v3/settings/oidc` | Create or update the OIDC configuration (admin) |
| <M>DELETE</M> | `/api/v3/settings/oidc` | Delete the OIDC configuration (admin) |
| <M>POST</M> | `/api/v3/settings/oidc/test` | Test OIDC discovery against the issuer (admin) |

### Audit Logs

| Method | Endpoint | Description |
| --- | --- | --- |
| <M>GET</M> | `/api/v3/audits` | List audit logs (paginated, filterable by action/search/date, admin) |
| <M>GET</M> | `/api/v3/audits/actions` | List distinct audit action types (admin) |
