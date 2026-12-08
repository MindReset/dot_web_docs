---
title: 设置 Dot 助手
description: 连接你的 AI Agent，管理个人设备和组织的设备软件。
---

连接 Dot 助手后，你可以让 AI Agent 操作个人设备或管理组织的设备软件。你可以在对话中请 Agent 阅读这份指南。本机辅助程序的设置和文件上传在你自己的电脑上进行。

有关于 Dot 的问题时，可以请 Agent 先在 [Dot 官方文档](https://dot.mindreset.tech/docs)中搜索并阅读相关页面，再附上来源链接回答。查阅公开文档无需连接账户。

把复制的设置指令粘贴到你想连接的 AI 对话并发送。请 Agent 先检查当前客户端支持的认证方式和已有的 MCP 配置，确认要连接哪类账户，再添加对应的连接。Client ID 和 Secret 由你在自己的终端输入。

## 选择要连接的账户

- **个人。** 在「我的账户 → API 访问」创建 OAuth 客户端，用于访问自己账号下的设备。[创建个人 OAuth 客户端](https://dot.mindreset.tech/docs/service/open/personal/create_oauth_client)
- **组织。** 由已启用组织的所有者或管理员在「组织 → API 访问」创建 OAuth 客户端，用于管理该组织的设备软件。[创建组织 OAuth 客户端](https://dot.mindreset.tech/docs/service/open/organization/credentials)

## 安装并连接

### 安装插件或 Agent Skills

插件和 Agent Skills 为你的 AI 提供查文档、操作设备和设计画板的指引。仓库直接提供安装所需的文件。

- **通过 Marketplace 安装。** 如果客户端支持从 GitHub 添加 Marketplace，添加 [Dot 助手 GitHub 仓库](https://github.com/MindReset/dot_assistant)，然后安装 Dot Assistant 插件。下方是 Codex 示例。

  ```bash
  codex plugin marketplace add https://github.com/MindReset/dot_assistant.git
  codex plugin add dot-assistant@mindreset-dot-assistant
  ```

- **从本机导入。** 用下方的 `git clone` 命令克隆仓库，再按客户端的本地安装方式，从 `skills/` 导入想用的 Agent Skills。能读取本地文件的 AI 也可以直接查看对应的 `SKILL.md`。[各客户端安装说明](https://github.com/MindReset/dot_assistant/blob/main/docs/agent-support.md)

### 连接 Dot 账户

你可以直接配置 MCP 连接来操作设备或管理组织的软件。使用本机辅助程序认证或从电脑上传设备软件时，按第 1 步安装它。客户端自行处理 OAuth 时，可以在第 3 步配置认证。

1. 在 macOS 或 Linux 上准备 Python 3.10 或更高版本、Git 和 [pipx](https://github.com/pypa/pipx#install-pipx)。克隆仓库并从仓库目录安装 `dot-assistant`。已有本机副本时，进入该目录后从 `pipx install` 开始。

   ```bash
   git clone https://github.com/MindReset/dot_assistant.git &&
     cd dot_assistant &&
     pipx install --python python3 . &&
     dot-assistant --help &&
     command -v dot-assistant
   ```

   要更新辅助程序，先更新本机仓库，再在仓库目录运行 `pipx install --force --python python3 .`。如果安装后找不到命令，运行 `pipx ensurepath`，再打开一个新的终端窗口。

2. 使用本机辅助程序认证时，在自己的交互式终端运行对应账户的那条命令，按提示输入 Client ID 和 Secret。已有可用配置时，直接使用它的名称。连接多个账户时，为每个账户取不同的配置名。请勿将凭据发到对话中或写进 MCP 配置。

   ```bash
   dot-assistant configure --profile personal --account personal
   dot-assistant configure --profile organization --account organization
   ```

   需要在 Dot 助手中添加、删除、排序或排程设备内容时，用新建的个人 OAuth 客户端和新配置名运行 `dot-assistant configure --profile personal-content --account personal --manage-tasks`。将连接中的 `--profile` 改为该名称。

3. 在 Agent 客户端添加指向 `https://dot.mindreset.tech/api/assistant/mcp` 的 Streamable HTTP MCP 连接。让客户端在同一台电脑上运行 `dot-assistant headers --profile <配置名称>`，读取辅助程序生成的 `Authorization` 请求头。令牌由客户端和辅助程序处理，无需在对话中粘贴。

   如果客户端自行处理 OAuth，按上方对应账户的凭据指南使用 `client_credentials` 和相应的 Scope，并将 MCP 地址作为 `resource` 发给 `https://dot.mindreset.tech/api/authV2/oauth2/token`。用返回的 Bearer 令牌连接，到期后重新换取。如果当前客户端无法使用这两种认证方式，仍可用它查阅公开文档。

4. 保存配置后，重新加载客户端并新建会话。请 Agent 通过个人连接调用 `dot_list_devices`，或通过组织连接调用 `dot_org_list_projects`。确认它使用了你选定的账户。成功返回空列表也表示连接正常。

如果之前使用本地连接，确认新连接可用后，在 AI 客户端中停用原来的连接。

### Codex 配置示例

在支持 [`http_headers_helper`](https://learn.chatgpt.com/docs/extend/mcp#streamable-http-servers) 的本机 Codex 中，将所选账户对应的配置段加入 `~/.codex/config.toml`。把 `/absolute/path/dot-assistant` 换成 `command -v` 返回的完整路径，`--profile` 使用保存凭据时的配置名称。这个连接使用本机辅助程序认证。如果旧连接已有 Bearer 令牌或 OAuth 登录，使用新的连接名称。

```toml
[mcp_servers.dot-assistant-personal]
url = "https://dot.mindreset.tech/api/assistant/mcp"
http_headers_helper = "'/absolute/path/dot-assistant' headers --profile personal"

[mcp_servers.dot-assistant-organization]
url = "https://dot.mindreset.tech/api/assistant/mcp"
http_headers_helper = "'/absolute/path/dot-assistant' headers --profile organization"
disabled_tools = ["dot_org_prepare_upload", "dot_org_complete_upload"]
```

组织配置中的 `disabled_tools` 将准备和确认上传交给本机辅助程序，由它处理签名地址。可用 `codex mcp list` 检查配置是否已加载，再用第 4 步的只读工具确认连接和权限。

## 排查连接

- **找不到辅助程序或工具。** 检查辅助程序的绝对路径、配置名称、客户端的本机执行权限，再重新加载配置。
- **认证失败。** 检查 OAuth 客户端是否属于所选账户，是否仍有效，并使用当前密钥。凭据更新后，用新名称保存配置，再更新连接里的 `--profile`。
- **工具列表与预期不同。** 检查会话正在使用个人还是组织连接。组织连接需要来自相应组织的 OAuth 客户端。

## 上传设备软件草稿

在包含构建产物的项目目录中，让 Agent 用 `dot_org_list_projects` 找到设备软件项目 ID（`firmwareId`）。确认项目、版本、渠道和文件后，再运行上传命令。以下示例将主程序包保存为公测版草稿。

```bash
dot-assistant upload --profile organization --firmware-id SOFTWARE_PROJECT_ID \
  --version 1.2.0-beta.1 --channel TESTING --ota ./build/application.bin
```

上传新版本时，从合并烧录包（`--merged`）、分段烧录包（`--archive`）和主程序包（`--ota`）中至少选一种。可用 `--updater ./build/updater.bin` 随所选文件一并提交更新器包。

`--release-notes` 可传入 JSON 文件，例如 `{"zh-Hans-CN": "更新首次启动提示"}`。文件需位于当前项目目录内。辅助程序直接上传文件，成功后返回 `uploadId`、版本 ID（`id`）、版本号和状态。新草稿的状态为 `draft`。如果文件已传完但确认中断，保留原上传 ID。

```bash
dot-assistant upload --profile organization --upload-id UPLOAD_ID
```

用同一个组织配置恢复确认。如果文件传输失败，请检查文件后重新上传。确认要发布或送审时，再调用 `dot_org_publish_version`，传入项目 `firmwareId` 和草稿返回的 `id`。测试版发布成功后为 `published`，正式版成功送审后为 `pending`。

重新提交被退回的正式版时，沿用原版本号和 `--channel RELEASED`，使用 `--revision-version-id` 和当前 `--review-id`。每种要保留的文件用一次 `--retain-file`，例如用 `--retain-file updater` 保留更新器包。需要保留的发布说明也要随命令提交。完成这次上传会直接重新送审，请在执行前确认。

[文件格式与发布渠道](https://dot.mindreset.tech/docs/service/open/organization_software/upload) · [发布版本](https://dot.mindreset.tech/docs/service/open/organization_software/publish) · [审核与重新提交](https://dot.mindreset.tech/docs/service/open/organization_software/review)
