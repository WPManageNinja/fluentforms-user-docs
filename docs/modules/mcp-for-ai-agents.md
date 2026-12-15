---
description: "Fluent Forms ships a built-in MCP server that connects your forms and entries to AI clients like Claude, Cursor, and Codex through the Model Context Protocol."
---

# MCP for AI Agents

Fluent Forms ships with a built-in **MCP (Model Context Protocol)** server that connects your forms to AI clients like **Claude Code, Claude Desktop, Cursor, and Codex**. After setup, your AI assistant can look up a form, read entries, check submission trends, or update a notification in an ordinary conversation. It needs no third-party proxy, no extra service to host, and no API keys outside WordPress.

MCP is a bridge between your AI client and Fluent Forms. Instead of you opening the admin and clicking around, the AI calls the same actions you would, through a secure, authenticated endpoint. You stay in control:

- Every request runs as the WordPress user whose **application password** you generate. The agent gets exactly that user's Fluent Forms access and form scope, so it can never reach a form its user cannot.
- Tools that change data run a preview-then-confirm step before they write.
- You can revoke access at any time.

> [!Note]
> Fluent Forms ships the AI agent tools, but they only become available once the companion **FluentHub** plugin is installed and active. [Step 2](#step-2-install-fluenthub) covers the install.

## Open the MCP settings

In your WordPress admin, go to **Fluent Forms → Global Settings → MCP for AI Agents**. This one page holds the on/off toggle, the list of available tools, the endpoint URL, and the connection snippet for your AI client.

## Step 1: Enable the MCP server

Switch on the **Enable MCP Server** toggle at the top of the page. Fluent Forms then exposes its abilities through the adapter, so AI agents can read and write your form data with your authorization.

![MCP for AI Agents settings page with an arrow pointing at the Enable MCP Server toggle](/images/modules/mcp-for-ai-agents/enable-mcp-server-toggle.png)

To pause access for every connected AI client at once, switch this toggle off. The endpoint stops responding to MCP requests immediately. You need no other changes.

## Step 2: Install FluentHub

Fluent Forms exposes its MCP tools through a small companion plugin called **FluentHub**. Until it is installed and active, the page shows a **FluentHub adapter not installed.** notice with an **Install** button.

![MCP settings page showing the available tools grid and an arrow pointing at the Install FluentHub button](/images/modules/mcp-for-ai-agents/available-tools-install-fluenthub.png)

Click **Install**. WordPress installs and activates the plugin in the background. The page then refreshes into the connected state and the endpoint fields appear.

- If FluentHub is installed but not active, the notice shows an **Open Plugins page** button instead. Activate **FluentHub** there and reload the page.
- If your user cannot install plugins, the notice shows a **Get FluentHub** link to download it.
- If the automatic install fails, the notice now tells you why. Fix that problem and click **Install** again, or install FluentHub manually as shown below.

> [!Note]
> To install it yourself, download FluentHub from [https://static.wpmanageninja.com/fluent-toolkit.zip](https://static.wpmanageninja.com/fluent-toolkit.zip). Upload the ZIP via **Plugins → Add New → Upload Plugin** and activate it. Then return to this page to see the endpoint fields.

## Step 3: Confirm the tools and endpoint

When the toggle is on, the page shows these details:

| Field | What it shows |
| --- | --- |
| **Available Tools** | The full list of tool names with the number of tools in brackets, for example **Available Tools (20)**. The tools are grouped by area: **Discovery**, **Forms**, **Entries**, **Reports**, **Integrations**, **Design**, and **Notifications**. Each tool is tagged **Read** or **Write** so you can see what an agent can change. Tools that need Fluent Forms Pro carry a **Pro** tag. Use the **Search tools** box to filter the list. |
| **Endpoint URL** | The address your AI client connects to, usually `https://your-site.com/wp-json/fluentform/mcp`. Click **Copy** to grab it in one click. |

If the tool count shows `0`, the toggle in Step 1 is probably off, or FluentHub is not active.

If FluentHub is active, the page can also show a **FluentHub** connection card. Use it to connect your AI app through FluentHub. Only a site administrator can turn the FluentHub MCP server on. If it cannot be turned on, the card tells you why.

> [!Note]
> The MCP tools are also registered with the **WordPress Abilities REST API**. Any client that reads abilities from WordPress can discover and run them, and every request still runs with the permissions of the authenticated WordPress user.

## Step 4: Generate a WordPress application password

AI clients sign in with a **WordPress application password**. WordPress 5.6 and later include this feature, so you need no extra plugin. Each application gets its own password, so you can revoke one AI client without affecting your main login or your other tools.

The MCP settings page links straight to the right screen. Click **Create application password** just under the **Endpoint URL** field.

To create a password:

1. In WordPress admin, go to **Users → Profile** and scroll down to the **Application Passwords** section.
2. Enter a name that identifies the connection (for example, `mcp`, `Claude Code`, or `Cursor`). This name appears in the table so you can tell connections apart.
3. Click **Add Application Password**.

![WordPress profile page showing the New Application Password Name field filled in with an arrow pointing at the Add Application Password button](/images/modules/mcp-for-ai-agents/wp-application-password-create.png)

WordPress generates a one-time password in the format `xxxx xxxx xxxx xxxx xxxx xxxx`. Click **Copy** and save it somewhere safe. **WordPress shows this password only once and cannot retrieve it later.**

![WordPress profile page showing the newly generated application password with the Copy button](/images/modules/mcp-for-ai-agents/wp-application-password-generated.png)

## Step 5: Connect your AI client

Back on **MCP for AI Agents**, scroll to the connection fields. Fluent Forms encodes your credentials and pre-fills a ready-to-paste snippet for the AI client you pick.

1. In the **WordPress username** field, type the username you generated the password for.
2. Paste the **Application password** into the password field. Spaces are optional.
3. Pick the tab matching your AI client: **Claude Code**, **Claude Desktop**, **Cursor**, **Codex**, or **Other / curl**.
4. Click **Copy snippet**.

![MCP settings page with the username and application password filled in and an arrow pointing at the Copy snippet button](/images/modules/mcp-for-ai-agents/connect-client-copy-snippet.png)

Fluent Forms names each connection after your site's address, for example `ff-crm-local` for `crm.local`. Because every site gets its own name, you can connect one AI app to several sites and tell them apart.

The browser base64-encodes the Basic auth header for you. You do not encode anything manually, and your password never leaves the page.

> [!Warning]
> The generated snippet already contains your encoded credentials. Treat it like a password: never paste it into a public repository, a shared chat, or a screenshot.

### Before you start: Node.js and npx

Some clients need **Node.js** (which includes `npx`) on your computer:

| Client | Needs Node.js/npx? |
| --- | --- |
| **Claude Code** | Yes — the client itself installs through npm. |
| **Claude Desktop** | Yes — it reaches your site through a small `npx` helper. |
| **Codex** | Yes, if your snippet starts with `npx`. |
| **Cursor** | No — it connects to the URL directly. |

To check whether you already have it, open Terminal (macOS) or Command Prompt (Windows) and run:

```
node -v
```

A version number like `v20.11.0` means Node.js is installed. If you get "command not found", download the **LTS** installer from [nodejs.org](https://nodejs.org), run it, then close and reopen your terminal.

> [!Tip]
> If you are not comfortable in a terminal, ask your AI agent to check and install it for you.

### Connecting Claude Code

This is the full Claude Code flow as a worked example. The other clients follow the same idea. Only the snippet format and the place you paste it change.

**1. Copy the snippet.** With your username and application password filled in, select the **Claude Code** tab and click **Copy snippet**. It looks like this:

```
claude mcp add \
  --transport http \
  ff-your-site https://your-site.com/wp-json/fluentform/mcp \
  --header "Authorization: Basic <encoded-credentials>"
```

**2. Run it in your terminal.** Paste the snippet into the terminal where Claude Code is installed and press Enter.

**3. Check the confirmation.** Claude Code confirms that the `ff-your-site` MCP server was added to your local config, pointed at your endpoint with the Basic auth header:

![Claude Code terminal confirming the fluentform MCP server was added to the local config](/images/modules/mcp-for-ai-agents/claude-code-terminal-confirm.png)

To verify the connection at any time, run `claude mcp list` or `claude mcp get ff-your-site`. Use the connection name from your snippet.

### Connecting Claude Desktop

Claude Desktop reads its MCP servers from a configuration file, and it opens that file for you.

1. Go to **Settings → Developer → Edit Config**. Claude Desktop creates the file if it does not exist and shows where it lives. On macOS the path is `~/Library/Application Support/Claude/claude_desktop_config.json`. On Windows it is `%APPDATA%\Claude\claude_desktop_config.json`.
2. Open the file in a plain text editor, such as TextEdit on macOS or Notepad on Windows.
3. Paste the snippet from the **Claude Desktop** tab in Fluent Forms. Keep the surrounding JSON valid if you already have other servers listed.
4. Save the file and **fully quit Claude Desktop**, then open it again. Closing the window is not enough. Quit it from the menu bar (macOS) or the system tray (Windows).

### Connecting Cursor

1. In Cursor, open the command palette and search for **Cursor Settings**, then go to **Tools & MCPs** in the left sidebar.
2. Under **Installed MCP Servers**, click **New MCP Server**. Cursor opens an editor for the `mcp.json` config file.
3. Paste the snippet from the **Cursor** tab in Fluent Forms.
4. Save `mcp.json` and reload Cursor. Open **Tools & MCPs** again. The Fluent Forms server appears with all its available tools underneath.

## Step 6: Verify it's working

Open your AI client and ask it something only Fluent Forms would know. For example:

> _"List all my Fluent Forms and how many entries each one has."_

The agent calls your endpoint, fetches the data, and replies with your actual forms and entry counts. Real data in the reply means your connection is live and authenticated. You can now ask the AI to perform any of the actions in the next section.

## What your AI agent can actually do

Once connected, your AI client gets access to **20 Fluent Forms tools** (23 with Fluent Forms Pro). You do not call these by name. The AI picks the right tool from what you ask in plain language. The tools below are grouped by area.

### Forms

Tools for browsing and building your forms.

- **Get Forms Context** (Read) — Pulls a summary of your forms so the agent understands what exists before it acts.
- **List Forms** (Read) — Browses all your forms with their status and entry counts.
- **Get Form** (Read) — Inspects one form's fields, settings, and configuration.
- **Create Form** (Write) — Builds a new form from your description, the same way [Create a Form](/create-a-form) works in the builder.

**Example prompts:**

- _"List all my published forms and how many entries each one has."_
- _"Create a simple contact form with name, email, and message fields."_

### Entries and submissions

Tools for reading and managing the entries your forms collect. These mirror what you'd do on the [Managing Entries](/managing-entries) screen.

- **List Submissions** (Read) — Browses entries for a form, with filters like status or date range.
- **Get Submission** (Read) — Looks up one entry's full submitted data.
- **Update Submission Status** (Write) — Changes an entry's status, such as marking it read, unread, or favorite.
- **Add Submission Note** (Write) — Attaches an internal note to an entry.
- **Delete Submission** (Write) — Removes an entry.
- **Bulk Update Submissions** (Write) — Applies a status change to many entries at once.

**Example prompts:**

- _"Show me the last 10 entries from my Contact Form."_
- _"Mark every unread entry on the Job Application form as read."_

### Reports and stats

Tools for the numbers behind your forms, matching the [Reports Dashboard](/reports-dashboard-overview).

- **Get Form Stats** (Read) — Returns entry counts, views, and conversion rate for a form.
- **Get Submissions Trend** (Read) — Shows how submissions changed over a period of time.
- **Get Payment Summary** (Read) — Summarizes payments collected through a form, the same data you see in [Payment Reports](/payment-reports).
- **Get Submissions Report** (Read) — Builds a broader breakdown across entries, similar to [Submission Reports](/submission-reports).
- **Get Revenue Analysis**, **Get Completion Rate**, and **Get Subscription Report** (Pro) — Extra report tools that need Fluent Forms Pro.

**Example prompts:**

- _"What's the submission trend for my Newsletter form over the last 30 days?"_
- _"How much did the Donation form collect this month?"_

### Styling, fields, and integrations

Tools for changing how a form looks and what it contains.

- **List Integrations** (Read) — Lists the integrations connected to a form.
- **Get Form Styling** (Read) — Reads a form's current style settings.
- **Update Form Styling** (Write) — Updates a form's styles, the same settings the [Official Form Styler](/official-form-styler) exposes.
- **Update Form Fields** (Write) — Adds, edits, or reorders the fields on a form. Fields such as **Dropdown** and **Simple Text** are created with the correct field type.

**Example prompts:**

- _"Which integrations are connected to my Contact Form?"_
- _"Add a phone number field to my Registration form, right after the email field."_

### Email notifications

Tools for the emails a form sends after submission.

- **List Email Notifications** (Read) — Lists the notifications configured on a form.
- **Create or Update Email Notification** (Write) — Creates a new notification or updates an existing one, the same as [Admin & User Email Notifications](/setup-adminuser-email-notifications).

**Example prompts:**

- _"What email notifications are set up on my Contact Form?"_
- _"Add an admin notification on the Feedback form that emails me on every submission."_

## Describe a single form to AI browsers (WebMCP)

MCP lets an AI assistant manage your site. **AI Agents (WebMCP)** is different. It is a per-form setting that describes one form to AI-powered browsers, so they can fill it in reliably instead of guessing at field names. It adds metadata only. It does not let an agent submit the form on its own.

To turn it on:

- Open your form and go to **Configuration → Privacy & Data → AI Agents (WebMCP)**.
- Check **Expose this form to AI agents**. It is off by default.
- Set the **Tool Name**. It defaults to the form title.
- Add a **Tool Description** that says what the form does in one sentence.
- Save your settings.

Fluent Forms uses each field's label and help message to describe it to the browser, so clear labels give better results.

## Security and revoking access

Application passwords are scoped to a single connection, so revoking one only disconnects that AI client. Your main WordPress login and any other connected apps stay untouched.

- **Revoke an MCP connection:** Go to **Users → Profile → Application Passwords**, find the row by name, and click **Revoke**.
- **Disable MCP entirely:** Turn off the **Enable MCP Server** toggle on the settings page. The endpoint stops responding to MCP requests immediately.
- **Rotate credentials:** Revoke the old password and generate a new one. Re-copy the snippet from the settings page and paste it into your AI client.
- **Manager access:** [Fluent Forms managers](/setting-up-managers-access-control) can connect through FluentHub if they have at least one Fluent Forms permission, such as forms manager, entries viewer, or view payments. They see only the tools their permissions allow, and only for their assigned forms.
- **Writes stay under review:** Every tool tagged **Write** runs a preview-then-confirm step, so an agent cannot change a form or an entry without your confirmation.

> [!Tip]
> Give each AI client its own application password, such as one for Cursor and one for Claude Desktop. You can then revoke a single client without breaking the others.

## Troubleshooting

- **Available Tools shows 0.** Make sure the **Enable MCP Server** toggle is on and FluentHub is active. The count refreshes when the adapter reconnects.
- **The FluentHub notice is still showing after installing.** Hard-refresh the settings page. If it persists, go to **Plugins** and confirm **FluentHub** is both installed and **Active**.
- **"Unauthorized" error in the AI client.** The username or application password is wrong. Generate a new password, copy it immediately, and paste it into the settings page. Then re-copy the snippet into your client.
- **Fluent Forms tools not appearing in the AI client.** Restart the client fully after you run the connect command or save the config file. Closing the window is usually not enough. Quit Claude Desktop from the menu bar or system tray and reopen it.
- **Claude Desktop or Codex shows a "server failed to start" error.** Node.js is probably missing. Run `node -v` in your terminal. If you get "command not found", install the LTS release from [nodejs.org](https://nodejs.org) and restart the client.
- **Claude Desktop loses all its MCP servers after an edit.** The `claude_desktop_config.json` file has a JSON syntax error, usually a missing or extra comma. Paste the file into your AI agent and ask it to fix the syntax.
- **Connection works locally but not in production.** Confirm the **Endpoint URL** uses the same scheme (`http` or `https`) and domain your AI client is configured with. WordPress application passwords also require a reachable REST API at `/wp-json/`.

If a problem remains, see [How to Get Support](/get-support).
