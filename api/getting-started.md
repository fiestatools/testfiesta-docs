# Getting Started

TestFiesta provides a RESTful API that allows you to programmatically interact with your test cases, test runs, and other resources. This guide will help you get started with using our API.

TestFiesta also offers:

* A [TestRail API Shim](testrail-api-shim.md), so existing TestRail scripts work unchanged.
* An [MCP Server](mcp-server.md), so AI assistants and agents such as Claude, Cursor and VS Code can work with your TestFiesta data.

All three use the same API tokens.

## Authentication

All API requests must be authenticated using an API token. This token should be included in the `Authorization` header of your HTTP requests using the Bearer authentication scheme:

```bash
Authorization: Bearer your_api_token_here
```

### Creating an API Token

First, log in to your TestFiesta account.

On the top navigation bar, there is a user dropdown menu. Click on it and select "Settings".&#x20;

<figure><img src="../.gitbook/assets/api-getting-started-1.png" alt=""><figcaption></figcaption></figure>

On the settings page, navigate to the "API Keys" section.

<figure><img src="../.gitbook/assets/api-getting-started-2.png" alt=""><figcaption></figcaption></figure>

After clicking on the "Create API key" button, a slide-out form will open.&#x20;

<figure><img src="../.gitbook/assets/api-getting-started-3.png" alt=""><figcaption></figcaption></figure>

Fill in the form with the following details:

* Give your token a descriptive name
* Set an expiration date. You can also customize the expiration date if not available on the dropdown using a custom date picker in the form by choosing "Custom Date" option. Also you can set the token to never expire by choosing "No expiration" option.
* Set the token permissions. You can select the permissions you want to grant to the API key.

After you fill in the form, click on the "Create" button. A dialog will open asking you to copy the API key.  API Key is prefixed with `testfiesta_`. You can use this API key in your HTTP requests. Click on the "I've saved my API code" checkbox and then click "Got it" to close the dialog after you have copied the API key.

<figure><img src="../.gitbook/assets/api-getting-started-4.png" alt=""><figcaption></figcaption></figure>

⚠️ **Important**: Keep your API token secure and never share it. If your token is compromised, revoke it immediately and create a new one.

## Pagination

API responses that return a list of items (e.g., test cases, test runs) are paginated. The response format includes the pagination object with the following properties:

* `count`: Total number of items
* `items`: Array of items (e.g., test cases, test runs)

### Query Parameters

* `limit`: Number of items per page
* `offset`: Offset of the first item in the current page

### Example

```http
GET /v1/{handle}/projects/{key}/cases?limit=10&offset=0
```

Here is the example response:

```json
{
  "count": 10,
  "items": [
    {
      "uid": 1,
      "name": "Test Case 1",
      "description": "Description of Test Case 1",
      "priority": 1,
      "status": 1,
    },
    {
      "uid": 2,
      "name": "Test Case 2",
      "description": "Description of Test Case 2",
      "priority": 1,
      "status": 1,
    }
  ]
}
```

## Changing links between items

Updates to test runs, test plans and milestones change their links with explicit **add** and **remove** fields. Links you don't mention are left as they are.

| Endpoint | Fields |
| --- | --- |
| `PATCH /v1/{handle}/projects/{key}/runs/{id}` | `addCaseRefs` / `removeCaseRefs`, `addMilestoneUids` / `removeMilestoneUids`, `addPlanUids` / `removePlanUids`, `addTagUids` / `removeTagUids` |
| `PATCH /v1/{handle}/projects/{key}/milestones/{id}` | `addRunUids` / `removeRunUids`, `addPlanUids` / `removePlanUids`, `addTagUids` / `removeTagUids` |
| `PATCH /v1/{handle}/projects/{key}/plans/{id}` | `addRunUids` / `removeRunUids`, `addMilestoneUids` / `removeMilestoneUids`, `addTagUids` / `removeTagUids` |

For example, to link a run to milestone 7 and drop tag 3:

```http
PATCH /v1/{handle}/projects/{key}/runs/42
```

```json
{ "addMilestoneUids": [7], "removeTagUids": [3] }
```

A few rules:

* Test cases are referenced by their reference number (`testCaseRef`), which stays the same across a case's versions. Creating a run takes `caseRefs`.
* Adding a run to a test plan copies it into the plan. To remove it later, use the UID of the copy.
* The earlier list fields (`caseUids`, `milestoneUids`, `runUids`, `planIds`, `runIds`, `tagUids` on these updates, and `caseUids` when creating a run) are no longer accepted and return `422`.

## Next Steps

* Check out our [API Endpoints](api-endpoints.md) documentation for detailed information about available endpoints.
* Connect an AI assistant with the [MCP Server](mcp-server.md).
