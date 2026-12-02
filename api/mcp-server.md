---
description: >-
  Connect AI assistants and agents (Claude, Cursor, VS Code and other MCP
  clients) to TestFiesta with the TestFiesta MCP server.
---

# MCP Server

TestFiesta provides a [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server, so AI assistants and agents can work with your test management data directly. An assistant connected to TestFiesta can, for example:

* "List the failing executions in the latest regression run of project WEB."
* "Create test cases for the password reset flow in the *Authentication* folder."
* "Make a test run from every high-priority case and add it to milestone 2.4."

The MCP server uses the same data, permissions and validation as the [Core API](api-endpoints.md). Anything an assistant does through MCP is limited to what its API key allows, and is recorded in the audit log just like an API request.

## Server URL

```
https://api.testfiesta.com/mcp/{handle}
```

* `{handle}` is your workspace handle: your username for a personal workspace, or the organization handle for an organization workspace. It's the same handle used in Core API paths.
* The server uses the MCP **Streamable HTTP** transport. It's stateless: clients send JSON-RPC requests with `POST`, and `GET`/`DELETE` return `405 Method Not Allowed`.

## Authentication

The MCP server authenticates with a **TestFiesta API key**, sent as a bearer token:

```bash
Authorization: Bearer testfiesta_your_api_key_here
```

To create a key, follow [Creating an API Token](getting-started.md#creating-an-api-token). The **permissions you give the key decide which tools an assistant can use**. For example, a key with only *Entities › View* can list and read test cases but can't create or delete anything. Tools the key isn't allowed to use return a `FORBIDDEN` error.

{% hint style="info" %}
Create a separate API key for each assistant or agent, with the fewest permissions it needs and an expiration date. You can revoke a key at any time from **Settings › API Keys** without affecting your other integrations.
{% endhint %}

{% hint style="warning" %}
MCP clients store the key in their configuration file. Keep that file private, and don't commit it to source control.
{% endhint %}

## Connecting a client

Replace `{handle}` and the API key in the examples below.

### Claude Code

```bash
claude mcp add --transport http testfiesta https://api.testfiesta.com/mcp/{handle} \
  --header "Authorization: Bearer testfiesta_your_api_key_here"
```

Run `/mcp` inside Claude Code to check that the `testfiesta` server is connected.

### Cursor

Add the server to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "testfiesta": {
      "url": "https://api.testfiesta.com/mcp/{handle}",
      "headers": {
        "Authorization": "Bearer testfiesta_your_api_key_here"
      }
    }
  }
}
```

### VS Code (GitHub Copilot agent mode)

Add the server to `.vscode/mcp.json`:

```json
{
  "servers": {
    "testfiesta": {
      "type": "http",
      "url": "https://api.testfiesta.com/mcp/{handle}",
      "headers": {
        "Authorization": "Bearer testfiesta_your_api_key_here"
      }
    }
  }
}
```

### Claude Desktop and other clients

Clients that can only launch local (stdio) MCP servers can connect through the open-source [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge, which needs Node.js. For Claude Desktop, add this to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "testfiesta": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://api.testfiesta.com/mcp/{handle}",
        "--header", "Authorization:${TESTFIESTA_AUTH}"
      ],
      "env": {
        "TESTFIESTA_AUTH": "Bearer testfiesta_your_api_key_here"
      }
    }
  }
}
```

Any other client that supports Streamable HTTP with custom headers can connect with the server URL and the `Authorization` header above.

## How the tools work

* **Projects are addressed by key.** Most tools take a `projectKey` such as `"WEB"` (case-insensitive). Call `list_projects` to find keys.
* **IDs** are the numeric `uid` values returned by list and get tools. One exception: `get_case` and `update_case` take a test case's reference number (`testCaseRef`), which stays the same across versions, while `delete_case` takes the `uid` of a version.
* **Pagination.** List tools accept `limit` (1–100, default 50) and `offset`, and return `{ "items": [...], "count": <total>, "nextOffset": <offset> }`.
* **Write tools take the request body in `data`.** It has the same fields as the matching [Core API](api-endpoints.md) request body, and each tool publishes its full input schema to the client. For example, `create_cases` takes `{ "projectKey": "WEB", "data": [{ "name": "Login succeeds", "parentId": 12 }] }`.
* **Errors** are returned as tool errors (`isError: true`) carrying the Core API error body, so the assistant can read them and correct itself:

```json
{
  "message": "\"data.name\" is required",
  "code": "VALIDATION_ERROR",
  "fieldErrors": { "data.name": ["\"data.name\" is required"] }
}
```

  `code` is one of `VALIDATION_ERROR`, `NOT_FOUND`, `FORBIDDEN`, `UNAUTHORIZED` or `INTERNAL_ERROR`. Messages follow the `Accept-Language` header (English and French).
* **Tool hints.** Every tool declares whether it is read-only or destructive, so clients can ask for confirmation before changes such as deletes.

## Tools

The tools below require the listed API key permission. "Membership only" means any valid key for the workspace can use the tool.

#### Projects

| Tool | Description | Arguments | Required permission |
| --- | --- | --- | --- |
| `list_projects` | List the projects in this workspace, including their keys. | `limit`?, `offset`? | Membership only |
| `get_project` | Get a project by key. | `projectKey` | Membership only |
| `create_project` | Create a new project in this workspace. | `data` | Project › Create / Edit (`write_project`) |
| `update_project` | Update a project's details. | `projectKey`, `data` | Project › Create / Edit (`write_project`) |
| `delete_project` | Delete a project. | `projectKey` | Project › Delete (`delete_project`) |

#### Folders

| Tool | Description | Arguments | Required permission |
| --- | --- | --- | --- |
| `list_folders` | List the test case folders in a project. Folder IDs are used as `parentId` for cases. | `projectKey`, `limit`?, `offset`? | Entities › View (`read_entity`) |
| `get_folder` | Get a folder by ID. | `projectKey`, `id` | Activities › View (`read_activity`) |
| `create_folder` | Create a folder under the parent folder `parentId` (use list_folders to find the root folder). | `projectKey`, `data` | Entities › Create / Edit (`write_entity`) |
| `update_folder` | Rename or move a folder. | `projectKey`, `id`, `data` | Entities › Create / Edit (`write_entity`) |
| `delete_folder` | Delete a folder. | `projectKey`, `id` | Entities › Delete (`delete_entity`) |

#### Test cases

| Tool | Description | Arguments | Required permission |
| --- | --- | --- | --- |
| `list_cases` | List active test cases in a project, newest first. Filter by name, priority or tag. | `projectKey`, `limit`?, `offset`?, `q`?, `priority`?, `tag`? | Entities › View (`read_entity`) |
| `get_case` | Get the latest version of a test case by its case reference number. | `projectKey`, `id` | Entities › View (`read_entity`) |
| `create_cases` | Create one or more test cases. `data` is an array of cases; `parentId` is the folder ID. | `projectKey`, `data` | Entities › Create / Edit (`write_entity`) |
| `update_case` | Update a test case in place. Only the fields given in `data` change. | `projectKey`, `id`, `data` | Entities › Create / Edit (`write_entity`) |
| `delete_case` | Delete a test case by its `uid`. | `projectKey`, `id` | Entities › Delete (`delete_entity`) |

#### Shared steps

| Tool | Description | Arguments | Required permission |
| --- | --- | --- | --- |
| `list_shared_steps` | List the reusable shared steps in a project. | `projectKey`, `limit`?, `offset`? | Membership only |
| `get_shared_step` | Get a shared step by ID. | `projectKey`, `id` | Membership only |
| `create_shared_step` | Create a shared step that test cases can reference. | `projectKey`, `data` | Shared steps › Create / Edit (`write_step`) |
| `update_shared_step` | Update a shared step. Only the fields given in `data` change. | `projectKey`, `id`, `data` | Shared steps › Create / Edit (`write_step`) |
| `delete_shared_step` | Delete a shared step. | `projectKey`, `id` | Shared steps › Delete (`delete_step`) |

#### Templates

| Tool | Description | Arguments | Required permission |
| --- | --- | --- | --- |
| `list_templates` | List the test case templates in a project. Templates define a case's custom fields. | `projectKey`, `limit`?, `offset`?, `name`?, `createdByIds`?, `creationStartDate`?, `creationEndDate`? | Membership only |
| `get_template` | Get a test case template by ID. | `projectKey`, `id` | Membership only |
| `create_template` | Create a test case template. | `projectKey`, `data` | Templates › Create / Edit (`write_template`) |
| `update_template` | Update a test case template. Only the fields given in `data` change. | `projectKey`, `id`, `data` | Templates › Create / Edit (`write_template`) |
| `delete_template` | Delete a test case template. | `projectKey`, `id` | Templates › Delete (`delete_template`) |

#### Custom fields

| Tool | Description | Arguments | Required permission |
| --- | --- | --- | --- |
| `list_custom_fields` | List the custom fields defined in a project. | `projectKey`, `limit`?, `offset`?, `entityType`? | Membership only |
| `get_custom_field` | Get a custom field by ID. | `projectKey`, `id` | Membership only |
| `create_custom_field` | Create a custom field. | `projectKey`, `data` | Custom fields › Add / Edit (`write_custom_field`) |
| `update_custom_field` | Update a custom field. Only the fields given in `data` change. | `projectKey`, `id`, `data` | Custom fields › Add / Edit (`write_custom_field`) |
| `delete_custom_field` | Delete a custom field. | `projectKey`, `id` | Custom fields › Delete (`delete_custom_field`) |

#### Tags

| Tool | Description | Arguments | Required permission |
| --- | --- | --- | --- |
| `list_tags` | List the tags in this workspace. Tags are shared across projects. | `limit`?, `offset`?, `entityType`? | Membership only |
| `get_tag` | Get a tag by ID. | `id` | Membership only |
| `create_tag` | Create a tag. | `data` | Tags › Add / Edit (`write_tag`) |
| `update_tag` | Update a tag. Only the fields given in `data` change. | `id`, `data` | Tags › Add / Edit (`write_tag`) |
| `delete_tag` | Delete a tag. | `id` | Tags › Delete (`delete_tag`) |

#### Milestones

| Tool | Description | Arguments | Required permission |
| --- | --- | --- | --- |
| `list_milestones` | List the milestones in a project, optionally filtered by name. | `projectKey`, `limit`?, `offset`?, `q`? | Entities › View (`read_entity`) |
| `get_milestone` | Get a milestone by ID. | `projectKey`, `id` | Entities › View (`read_entity`) |
| `create_milestone` | Create a milestone. | `projectKey`, `data` | Entities › Create / Edit (`write_entity`) |
| `update_milestone` | Update a milestone. Only the fields given in `data` change. | `projectKey`, `id`, `data` | Entities › Create / Edit (`write_entity`) |
| `delete_milestone` | Delete a milestone. | `projectKey`, `id` | Entities › Delete (`delete_entity`) |

#### Test plans

| Tool | Description | Arguments | Required permission |
| --- | --- | --- | --- |
| `list_plans` | List the test plans in a project. Archived plans are excluded unless `archived` is true. | `projectKey`, `limit`?, `offset`?, `status`?, `priority`?, `minCreatedAt`?, `maxCreatedAt`?, `archived`? | Entities › View (`read_entity`) |
| `get_plan` | Get a test plan by ID. | `projectKey`, `id` | Entities › View (`read_entity`) |
| `create_plan` | Create a test plan. | `projectKey`, `data` | Entities › Create / Edit (`write_entity`) |
| `update_plan` | Update a test plan. Only the fields given in `data` change. | `projectKey`, `id`, `data` | Entities › Create / Edit (`write_entity`) |
| `delete_plan` | Delete a test plan. | `projectKey`, `id` | Entities › Delete (`delete_entity`) |

#### Test runs

| Tool | Description | Arguments | Required permission |
| --- | --- | --- | --- |
| `list_runs` | List the test runs in a project. | `projectKey`, `limit`?, `offset`? | Activities › View (`read_activity`) |
| `get_run` | Get a test run by ID. | `projectKey`, `id` | Activities › View (`read_activity`) |
| `create_run` | Create a test run containing existing test cases (`caseUids`). | `projectKey`, `data` | Entities › Create / Edit (`write_entity`) |
| `update_run` | Update a test run, e.g. rename it, change its cases or archive it. | `projectKey`, `id`, `data` | Entities › Create / Edit (`write_entity`) |
| `delete_run` | Delete a test run. | `projectKey`, `id` | Entities › Create / Edit (`write_entity`) |

#### Test executions

| Tool | Description | Arguments | Required permission |
| --- | --- | --- | --- |
| `list_executions` | List the test executions in a project. | `projectKey`, `limit`?, `offset`? | Activities › View (`read_activity`) |
| `get_execution` | Get a test execution by ID. | `projectKey`, `id` | Activities › View (`read_activity`) |
| `create_execution` | Add a test case (`testCaseUid`) to a test run (`testRunUid`) as a new execution. | `projectKey`, `data` | Activities › Create / Edit (`write_activity`) |
| `update_execution` | Update a test execution, e.g. its status, assignee (`assignedTo`) or steps. | `projectKey`, `id`, `data` | Activities › Create / Edit (`write_activity`) |
| `delete_execution` | Delete a test execution. | `projectKey`, `id` | Activities › Delete (`delete_activity`) |

#### Data import

| Tool | Description | Arguments | Required permission |
| --- | --- | --- | --- |
| `import_test_data` | Bulk-import folders, cases, runs and executions (e.g. CI results), matched by `externalId`. Processed asynchronously; imported entities appear after the background import finishes. | `projectKey`, `data` | Activities › Create / Edit (`write_activity`) |
| `create_case_log_upload_urls` | Get presigned URLs for uploading execution log files (attachments) directly to storage. | `projectKey`, `data` | Activities › Create / Edit (`write_activity`) |

## Limitations

* `import_test_data` runs in the background, like the [Bulk Import](api-endpoints.md) endpoint. It returns as soon as the import is accepted, and the imported entities appear when processing finishes.
* `create_case_log_upload_urls` returns presigned URLs. The assistant (or your tooling) uploads the files to those URLs directly; file contents never pass through the MCP server.
* Sign-in with OAuth (connecting without pasting an API key) isn't supported yet. Use an API key as described above.
