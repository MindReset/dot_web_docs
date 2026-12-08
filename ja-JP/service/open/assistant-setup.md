---
title: Dot Assistant をセットアップする
description: AI エージェントを接続し、個人のデバイスや組織のデバイスソフトウェアを管理します。
---

Dot Assistant を接続すると、AI エージェントから個人のデバイスを操作し、組織のデバイスソフトウェアを管理できます。チャットでエージェントにこのガイドを読んでもらうこともできます。ヘルパーの設定やファイルのアップロードは手元のコンピューターで行います。

Dot について知りたいことがあれば、[Dot 公式ドキュメント](https://dot.mindreset.tech/docs)で該当するページを探して読み、参照先とともに回答するようエージェントに依頼できます。公開ドキュメントの閲覧にアカウント接続は不要です。

コピーしたセットアップ手順を、利用する AI チャットに貼り付けて送信します。クライアントが対応する認証方式と既存の MCP 設定を確認し、選んだアカウントの接続を追加するようエージェントに依頼します。Client ID と Secret は自分のターミナルで入力してください。

## 接続するアカウントを選ぶ

- **個人。** 「マイアカウント → API アクセス」で OAuth クライアントを作成すると、自分のデバイスにアクセスできます。[個人用 OAuth クライアントを作成する](https://dot.mindreset.tech/docs/service/open/personal/create_oauth_client)
- **組織。** 有効な組織のオーナーまたは管理者は、「組織 → API アクセス」で OAuth クライアントを作成して、組織のデバイスソフトウェアを管理できます。[組織用 OAuth クライアントを作成する](https://dot.mindreset.tech/docs/service/open/organization/credentials)

## インストールして接続する

### プラグインまたは Agent Skills をインストールする

プラグインや Agent Skills を追加すると、エージェントはドキュメントの検索、デバイスの操作、Canvas のレイアウト作成に関するガイドを参照できます。インストールに必要なファイルは GitHub リポジトリにあります。

- **Marketplace からインストールする。** GitHub から Marketplace を追加できるクライアントでは、[Dot Assistant のリポジトリ](https://github.com/MindReset/dot_assistant)を追加し、Dot Assistant プラグインをインストールします。以下は Codex の例です。

  ```bash
  codex plugin marketplace add https://github.com/MindReset/dot_assistant.git
  codex plugin add dot-assistant@mindreset-dot-assistant
  ```

- **ローカルから読み込む。** 下の `git clone` コマンドでリポジトリをクローンし、クライアントの手順に沿って `skills/` から必要な Agent Skills を読み込みます。ローカルファイルにアクセスできるエージェントは、対応する `SKILL.md` を直接読むこともできます。[クライアント別の導入方法](https://github.com/MindReset/dot_assistant/blob/main/docs/agent-support.md)

### Dot アカウントを接続する

デバイスの操作や組織のソフトウェアの管理には、リモート MCP 接続を直接設定できます。認証にローカルヘルパーを使う場合や、手元のコンピューターからアップロードする場合は、手順 1 でヘルパーをインストールします。クライアント自身が OAuth を処理する場合は、手順 3 で認証を設定できます。

1. macOS または Linux に Python 3.10 以降、Git、[pipx](https://github.com/pypa/pipx#install-pipx) を用意します。リポジトリをクローンし、そのディレクトリで `dot-assistant` をインストールします。クローン済みの場合は、そのディレクトリで `pipx install` から実行します。

   ```bash
   git clone https://github.com/MindReset/dot_assistant.git &&
     cd dot_assistant &&
     pipx install --python python3 . &&
     dot-assistant --help &&
     command -v dot-assistant
   ```

   ヘルパーを更新するには、クローンしたリポジトリを更新し、そのディレクトリで `pipx install --force --python python3 .` を実行します。インストール後にコマンドが見つからない場合は、`pipx ensurepath` を実行し、新しいターミナルを開いてください。

2. ローカルヘルパーで認証する場合は、手元の対話型ターミナルで選んだアカウントに対応するコマンドを実行します。画面の指示に従って Client ID と Secret を入力します。利用できるプロファイルがあれば再利用し、アカウントごとに異なる名前を使ってください。認証情報はチャットや MCP の設定ファイルに貼り付けないでください。

   ```bash
   dot-assistant configure --profile personal --account personal
   dot-assistant configure --profile organization --account organization
   ```

   Dot Assistant でデバイスのコンテンツを管理する場合は、新しく作成した個人用 OAuth クライアントで `dot-assistant configure --profile personal-content --account personal --manage-tasks` を実行します。接続設定の `--profile` に同じ名前を指定してください。

3. エージェントのクライアントで、`https://dot.mindreset.tech/api/assistant/mcp` への Streamable HTTP MCP 接続を追加します。同じコンピューターで `dot-assistant headers --profile <プロファイル名>` を実行して、生成された `Authorization` ヘッダーを使うよう設定します。トークンはヘルパーとクライアントが処理します。

   クライアント自身が OAuth を処理する場合は、選んだアカウントのガイドに従って `client_credentials` と該当するスコープを使います。MCP の URL を `resource` として `https://dot.mindreset.tech/api/authV2/oauth2/token` に送信します。取得した Bearer トークンを使用し、期限が切れたら再取得します。いずれの方式にも対応していないクライアントでも、公開ドキュメントを調べられます。

4. 設定を保存してクライアントに読み込み直し、新しいセッションを開きます。個人の接続では `dot_list_devices`、組織の接続では `dot_org_list_projects` を実行するようエージェントに依頼します。選んだアカウントの接続が使われているか確認してください。空の一覧が正常に返る場合も接続は成功です。

以前のローカル接続を使っていた場合は、新しい接続を確認してから AI クライアントで旧接続を無効にします。

### Codex の設定例

ローカルで [`http_headers_helper`](https://learn.chatgpt.com/docs/extend/mcp#streamable-http-servers) に対応する Codex を使い、選んだアカウントの設定を `~/.codex/config.toml` に追加します。`/absolute/path/dot-assistant` は `command -v` が返した絶対パスに置き換え、`--profile` に保存したプロファイル名を指定します。この接続の認証にはローカルヘルパーを使います。既存の接続で Bearer トークンまたは OAuth ログインを使っている場合は、新しい接続名を使ってください。

```toml
[mcp_servers.dot-assistant-personal]
url = "https://dot.mindreset.tech/api/assistant/mcp"
http_headers_helper = "'/absolute/path/dot-assistant' headers --profile personal"

[mcp_servers.dot-assistant-organization]
url = "https://dot.mindreset.tech/api/assistant/mcp"
http_headers_helper = "'/absolute/path/dot-assistant' headers --profile organization"
disabled_tools = ["dot_org_prepare_upload", "dot_org_complete_upload"]
```

組織の `disabled_tools` 設定では、アップロードの準備と完了をローカルヘルパーに任せます。ヘルパーは署名付き URL を処理します。`codex mcp list` で設定の読み込みを確認し、手順 4 の読み取り専用ツールで接続と権限を確認してください。

## 接続のトラブルシューティング

- **ヘルパーやツールが見つからない場合。** 実行ファイルの絶対パス、プロファイル名、クライアントのローカル実行権限を確認し、設定を読み込み直します。
- **認証に失敗した場合。** 選んだアカウントの有効な OAuth クライアントと最新の Secret を使っているか確認します。認証情報を変更したときは、新しい名前でプロファイルを保存し、接続設定の `--profile` を更新します。
- **想定したツールが表示されない場合。** セッションが個人と組織のどちらの接続を使っているか確認します。組織の接続には、その組織の OAuth クライアントが必要です。

## デバイスソフトウェアを下書きとしてアップロードする

ビルド成果物があるプロジェクトディレクトリで、`dot_org_list_projects` を使ってデバイスソフトウェアのプロジェクト ID（`firmwareId`）を調べるようエージェントに依頼します。プロジェクト、バージョン、チャネル、ファイルを確認してから、ヘルパーを実行します。この例では、メインプログラムパッケージを公開テスト版の下書きとして保存します。

```bash
dot-assistant upload --profile organization --firmware-id SOFTWARE_PROJECT_ID \
  --version 1.2.0-beta.1 --channel TESTING --ota ./build/application.bin
```

新しいバージョンをアップロードするには、一括書き込みパッケージ（`--merged`）、分割書き込みパッケージ（`--archive`）、メインプログラムパッケージ（`--ota`）の中から 1 つ以上を指定します。選んだファイルと一緒にアップデーターパッケージを追加するには、`--updater ./build/updater.bin` を指定します。

`--release-notes` には `{"ja-JP": "初回起動時のメッセージを更新"}` のような JSON ファイルを指定できます。ファイルは現在のプロジェクトディレクトリ内に置きます。アップロードが成功すると、`uploadId`、バージョン ID（`id`）、バージョン番号、状態が返ります。新しい下書きの状態は `draft` です。ファイルの送信後に完了処理が中断された場合は、アップロード ID を控えてください。

```bash
dot-assistant upload --profile organization --upload-id UPLOAD_ID
```

完了処理の再開には、同じ組織のプロファイルを使います。ファイル送信に失敗した場合は、ファイルを確認してからアップロードをやり直します。公開または審査申請の準備ができたら、プロジェクトの `firmwareId` と下書きの `id` を指定して `dot_org_publish_version` を実行します。テスト版は公開後に `published`、正式版は審査申請後に `pending` になります。

修正を求められた正式版を再申請するには、元のバージョンと `--channel RELEASED`、`--revision-version-id`、現在の `--review-id` を指定します。残すファイルの種類ごとに `--retain-file` を指定します。アップデーターパッケージを保持する場合は `--retain-file updater` を指定します。残すリリースノートも含めます。このアップロードが完了すると再申請されるため、実行前に内容を確認してください。

[ファイル形式とリリースチャネル](https://dot.mindreset.tech/docs/service/open/organization_software/upload) · [バージョンの公開](https://dot.mindreset.tech/docs/service/open/organization_software/publish) · [審査と再申請](https://dot.mindreset.tech/docs/service/open/organization_software/review)
