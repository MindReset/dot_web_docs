---
title: Set up Dot Assistant
description: Connect your AI agent to manage personal devices and your organization's device software.
---

Connect Dot Assistant to control your personal devices or manage your organization's device software with an AI agent. You can ask an agent to read this guide in chat. Set up the local helper and upload files from your own computer.

For questions about Dot, ask your agent to search the [official Dot docs](https://dot.mindreset.tech/docs), read the relevant pages, and link to the sources in its answer. The public docs are available without connecting an account.

Paste the setup instructions into the AI chat you want to use. Ask the agent to check the client's authentication options and existing MCP connections, confirm which account to connect, and add the matching connection. Enter the Client ID and Secret yourself in your terminal.

## Choose an account

- **Personal.** Create a client in My account → API access to use the devices on your account. [Create a personal OAuth client](https://dot.mindreset.tech/docs/service/open/personal/create_oauth_client)
- **Organization.** An owner or admin of an enabled organization can create a client in Organization → API access to manage its device software. [Create an organization OAuth client](https://dot.mindreset.tech/docs/service/open/organization/credentials)

## Install and connect

### Install the plugin or Agent Skills

The plugin and Agent Skills give your agent guidance for looking up docs, operating devices, and designing Canvas layouts. The installation files are in the GitHub repository.

- **Install from a marketplace.** If your client can add a marketplace from GitHub, add the [Dot Assistant repository](https://github.com/MindReset/dot_assistant) and install the Dot Assistant plugin. See the Codex example below.

  ```bash
  codex plugin marketplace add https://github.com/MindReset/dot_assistant.git
  codex plugin add dot-assistant@mindreset-dot-assistant
  ```

- **Load from a local checkout.** Use the `git clone` command below, then follow your client's manual install steps to load the Agent Skills you want from `skills/`. An agent with local file access can also read the corresponding `SKILL.md` files. [Client installation options](https://github.com/MindReset/dot_assistant/blob/main/docs/agent-support.md)

### Connect a Dot account

You can configure a remote MCP connection directly to control devices or manage your organization's software. Follow step 1 for local helper authentication or uploads from your computer. If your client handles OAuth itself, configure it in step 3.

1. On macOS or Linux, you need Python 3.10 or later, Git, and [pipx](https://github.com/pypa/pipx#install-pipx). Clone the repository and install `dot-assistant` from that directory. If you already have a local checkout, open it and start at `pipx install`.

   ```bash
   git clone https://github.com/MindReset/dot_assistant.git &&
     cd dot_assistant &&
     pipx install --python python3 . &&
     dot-assistant --help &&
     command -v dot-assistant
   ```

   To update the helper, update your local checkout, then run `pipx install --force --python python3 .` from that directory. If the command is missing after installation, run `pipx ensurepath` and open a new terminal window.

2. To authenticate with the local helper, run the command for your account in your own interactive terminal. Enter your Client ID and Secret when prompted. Reuse a working profile if you have one. Choose a different profile name for each account. Keep credentials out of chat and MCP configuration.

   ```bash
   dot-assistant configure --profile personal --account personal
   dot-assistant configure --profile organization --account organization
   ```

   To manage device content in Dot Assistant, use a newly created personal OAuth client and set up a new profile using `dot-assistant configure --profile personal-content --account personal --manage-tasks`. Use that name in the connection’s `--profile` setting.

3. Add a Streamable HTTP MCP connection to `https://dot.mindreset.tech/api/assistant/mcp`. Configure the client to run `dot-assistant headers --profile <profile-name>` on the same computer and use the resulting `Authorization` header. The helper and client handle the token locally.

   If the client handles OAuth itself, follow the credential guide for your account to use `client_credentials` and the applicable scopes. Send the MCP URL as `resource` to `https://dot.mindreset.tech/api/authV2/oauth2/token`. Use the returned Bearer token and exchange the credentials again when it expires. If your client supports neither method, you can still use it to look up the public docs.

4. Save the configuration, reload the client, and start a new session. Ask the agent to call `dot_list_devices` on the personal connection or `dot_org_list_projects` on the organization connection. Check that it used the account you chose. A successful empty list also verifies the connection.

If you used the previous local connection, disable that entry in your AI client after verifying the new one.

### Codex configuration example

With a local Codex release that supports [`http_headers_helper`](https://learn.chatgpt.com/docs/extend/mcp#streamable-http-servers), add the entry for your chosen account to `~/.codex/config.toml`. Replace `/absolute/path/dot-assistant` with the full path from `command -v` and set `--profile` to the name you saved. Use the local helper to authenticate this connection. Choose a new server name if a previous entry already uses a Bearer token or OAuth login.

```toml
[mcp_servers.dot-assistant-personal]
url = "https://dot.mindreset.tech/api/assistant/mcp"
http_headers_helper = "'/absolute/path/dot-assistant' headers --profile personal"

[mcp_servers.dot-assistant-organization]
url = "https://dot.mindreset.tech/api/assistant/mcp"
http_headers_helper = "'/absolute/path/dot-assistant' headers --profile organization"
disabled_tools = ["dot_org_prepare_upload", "dot_org_complete_upload"]
```

The organization's `disabled_tools` setting leaves upload preparation and confirmation to the local helper, which handles signed upload URLs. Use `codex mcp list` to check that the configuration loaded. Then use the read-only call from step 4 to verify the connection and permissions.

## Troubleshoot a connection

- **Helper or tools missing.** Check the absolute executable path, the profile name, and the client's permission to run local commands. Reload the configuration.
- **Authentication failed.** Check that the OAuth client belongs to the chosen account and that the client and secret are current. When credentials change, save them under a new profile name and update `--profile` in the connection.
- **Unexpected tools.** Check whether the session is using the personal or organization connection. An organization connection needs a client from that organization.

## Upload a device software draft

From the project directory containing the build output, ask the agent to use `dot_org_list_projects` to find the device software project ID (`firmwareId`). Confirm the project, version, channel, and files before running the helper. This example saves a main application package as a public testing draft.

```bash
dot-assistant upload --profile organization --firmware-id SOFTWARE_PROJECT_ID \
  --version 1.2.0-beta.1 --channel TESTING --ota ./build/application.bin
```

For a new version, include at least one combined flash package (`--merged`), split flash package (`--archive`), or main application package (`--ota`). Use `--updater ./build/updater.bin` to add an updater package alongside those files.

Use `--release-notes` with a JSON file such as `{"en-US": "Update the first-run message"}`. Files must be inside the current project directory. The helper uploads them directly and returns the `uploadId`, version ID (`id`), version number, and state. A new draft has state `draft`. Keep the upload ID if the transfers finish and confirmation is interrupted.

```bash
dot-assistant upload --profile organization --upload-id UPLOAD_ID
```

Use the same organization profile when resuming confirmation. If a file transfer failed, check the files before starting a new upload. When you are ready to publish or submit for review, call `dot_org_publish_version` with the project `firmwareId` and draft `id`. A published test release has state `published`. A stable release submitted for review has state `pending`.

To resubmit a rejected stable release, use the original version with `--channel RELEASED`, `--revision-version-id`, and the current `--review-id`. Pass `--retain-file` once per file type you want to keep. For the updater package, use `--retain-file updater`. Include any release notes you want to preserve. Completing this upload resubmits the revision for review. Confirm before running it.

[File formats and release channels](https://dot.mindreset.tech/docs/service/open/organization_software/upload) · [Publish a version](https://dot.mindreset.tech/docs/service/open/organization_software/publish) · [Review and resubmission](https://dot.mindreset.tech/docs/service/open/organization_software/review)
