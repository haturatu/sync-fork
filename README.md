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
3. `gh api installation/repositories` で App がインストールされている全リポジトリを列挙し、
   その中からフォーク（`.fork == true`）だけを抽出
4. `xargs -P8` で並列に `gh repo sync` を実行し親と同期

## 注意

- `gh repo list`（＝`GET /user/repos`）は GitHub App のインストールトークンでは
  正しく動かないため、App 認証では `GET /installation/repositories` を使用しています。
- 列挙されるのは「App がインストールされているリポジトリ」のみです。
  すべてのフォークを同期したい場合は、App をアカウント全体
  （**All repositories**）にインストールしてください。特定リポジトリのみに
  インストールした場合は、そのフォークだけが対象になります。
