# sync-fork

フォークしたリポジトリを定期的に最新化する GitHub Actions ワークフローです。

## 概要

`.github/workflows/sync-forks.yml` は、自分のアカウントにあるすべてのフォークを
親リポジトリの最新状態に同期（`gh repo sync`）します。

- 毎週月曜 03:00 UTC に自動実行
- `workflow_dispatch` で手動実行も可能
- GitHub App のインストールトークンを使って認証するため、PAT は不要

## セットアップ

### 1. GitHub App の作成

- `https://github.com/settings/apps` → **New GitHub App**
- **Repository permissions** → **Contents: Read and write**
- **Where can this GitHub App be installed?** → **Only on this account**（または任意）
- 作成後、**App ID** をコピー
- **Private keys** → **Generate a private key** で PEM をダウンロード
- **Install App** で自分のアカウントにインストールし、**All repositories** を選択

### 2. シークレットの登録

このリポジトリの `Settings > Secrets and variables > Actions` に以下を追加:

- `APP_ID` = GitHub App の App ID
- `APP_PRIVATE_KEY` = ダウンロードした PEM の中身そのまま

### 3. ワークフローの有効化

このリポジトリを GitHub に push し、Actions タブでワークフローを有効化します。

## 動作の仕組み

1. `actions/create-github-app-token` で GitHub App のインストールトークンを生成
2. そのトークンを `GH_TOKEN` にセットして `gh` を認証
3. `gh repo list --fork` でインストール先の全フォークを列挙
4. `xargs -P8` で並列に `gh repo sync` を実行し親と同期

## 注意

- GitHub App 認証では `gh api user` が App の bot アカウントを返すため、
  ユーザー名での絞り込みは行わず、インストール先の全フォークを対象にします。
  App をアカウント全体にインストールしていれば、すべてのフォークが同期されます。
- 特定リポジトリのみにインストールした場合は、そのフォークだけが対象になります。
