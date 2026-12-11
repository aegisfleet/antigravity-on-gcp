# Antigravity on GCP (e2-micro Self-Hosted Runner)

Google Cloud Platform（GCP）の **Always Free 枠（`e2-micro`）** を活用し、**Google Antigravity CLI (`agy`)** と **GitHub Actions セルフホステッドランナー** を安全かつ安定して自動構築・運用するための管理ツールキットです。

Jules サービス終了に伴い、`aegisfleet/tool-survey-report` および `aegisfleet/amazon-product-article` をはじめとするリポジトリの定期調査・レポート自動生成・自律 PR 作成ワークフローを、Google AI Pro サブスクリプション枠を用いて GCP 上で完全移行・定常運転することを目的としています。

---

## 🎯 アーキテクチャ概要

```mermaid
flowchart TD
    subgraph GitHub ["GitHub / GitHub Actions"]
        WF["ワークフロー (schedule / dispatch)"]
        H1["[hosted] データ準備 / 商品検索"]
        ART["Artifact (データ)"]
        H2["[hosted] ビルド検証 / 自動マージ"]
        PR["Pull Request (aegisfleet 作成)"]
    end

    subgraph GCP ["GCP (us-west1 Always Free)"]
        subgraph VM ["Compute Engine: e2-micro (Ubuntu 24.04, 30GB, 2GB Swap)"]
            IAP["Cloud IAP (SSH ポート 22 外部開放なし)"]
            RUN1["actions-runner (tool-survey-report)"]
            RUN2["actions-runner (amazon-product-article)"]
            AGY["Antigravity CLI (agy 1.5.25 固定)"]
            CRON["日次ディスクメンテナンスタスク (3:00 AM)"]
            GH["GitHub CLI (gh)"]
        end
    end

    subgraph Auth ["認証 / クォータ"]
        OAUTH["Google AI Pro (OAuth トークン永続化)"]
        PAT["fine-grained PAT (PR 作成用)"]
    end

    WF --> H1
    H1 --> ART
    ART --> RUN1 & RUN2
    RUN1 & RUN2 --> AGY
    AGY -.->|Google AI Pro 枠| OAUTH
    AGY --> GH
    GH -.->|本人の PAT 認証| PAT
    GH --> PR
    PR --> H2
```

---

## 🚀 主な特徴

- 💰 **GCP Always Free 枠の完全活用**:
  - `e2-micro`（us-west1 / us-central1 / us-east1）、標準永続ディスク 30GB で月額基本コスト 0 円で運用。
  - ネットワークは **Standard Tier** を明示指定し、下り転送 **月200GBまで無料**（デフォルトの Premium Tier は無料枠が月1GBのみで、runner の送信量では超過課金が発生する）。なお外部 IPv4 アドレス料金（$0.005/時）は Tier によらず別途かかる。
  - RAM 1GB 環境でも安定動作するよう **2GB Swap** を自動構成し、`vm.swappiness=20` にチューニング。
- 🛡 **インバウンドポート全遮断 & Cloud IAP トンネル**:
  - ポート 22 番の外部インターネット開放は行わず、**Google Cloud Identity-Aware Proxy (Cloud IAP)** 経由でのみ安全にアクセス。ファイアウォールルールも自動検出・自動作成。
- ⚡ **CPU 命令セット ゲート検証（PCLMULQDQ チェック）**:
  - `agy` バイナリが SIGILL（不正命令例外）で異常終了する既報に対処。セットアップ冒頭で `/proc/cpuinfo` の `pclmulqdq` 命令有無を自動判定。
- 🧠 **Antigravity CLI (`agy`) 1.5.25 固定 & 実行環境の標準化**:
  - `AGY_CLI_DISABLE_AUTO_UPDATE=true` による意図しない自動更新の抑止。
  - ダミー `SSH_CONNECTION` を export し、OAuth ファイルトークンモードを確実に利用。
  - `settings.json` の permissions プリセット設定。
- 🏃 **マルチ runner サービス自動化**:
  - 専用ユーザー `runner` 配下にリポジトリごとの独立した runner サービス（`systemd`）を安全に登録・常駐化。
- 🧹 **30GB ディスク枯渇防止（自動メンテナンス cron）**:
  - `~runner/.gemini/antigravity/brain` 内の会話ログや一時ファイルを定期クリーンアップ（7日経過分を日次自動削除）。
- 🐍 **クロスプラットフォーム管理 CLI (`manager.py`)**:
  - 外部 Python パッケージへの依存ゼロ（標準ライブラリのみ）。Windows / macOS / Linux いずれのホストからでも対話メニューまたはサブコマンドで直感的に操作可能。

---

## 📋 前提条件

1. **Google Cloud SDK (`gcloud` CLI)**:
   - ホストマシンにインストールされ、ログイン・プロジェクト設定が完了していること。
     ```bash
     gcloud auth login
     gcloud config set project cloud-execution-environment
     ```
2. **GCP プロジェクト**:
   - Compute Engine API が有効化されていること。
3. **Google アカウント (Google AI Pro)**:
   - `agy login` 時にブラウザで認証を行うアカウント。
4. **対象 GitHub リポジトリの Runner 登録トークン**:
   - `Settings -> Actions -> Runners -> New self-hosted runner` から取得できる登録トークン（有効期限1時間）。

---

## 📁 ディレクトリ構成

```
antigravity-on-gcp/
├── .env.example              # 環境設定テンプレート
├── .gitignore                # Git 除外定義 (.env, 一時ファイル)
├── LICENSE                   # ライセンス
├── README.md                 # 本ドキュメント
├── manager.py                # ホスト側統合管理 CLI (Python 標準ライブラリ)
├── templates/
│   └── settings.json         # agy 設定ひな型 (permissions allow)
└── scripts/
    ├── host/                 # ホスト側ヘルパー
    │   ├── gcp_provision.py  # gcloud VM プロビジョニング / ファイアウォール
    │   └── gcp_ssh.py        # IAP トンネル SSH / SCP
    └── vm/                   # VM 内実行スクリプト群
        ├── 00-check-cpu.sh   # PCLMULQDQ 命令ゲート検証
        ├── 01-setup-os.sh    # Swap 2GB, OS 更新, 自動更新有効化
        ├── 02-setup-node-agy.sh # Node.js LTS, agy 1.5.25 固定インストール
        ├── 03-setup-gh.sh    # GitHub CLI (gh) インストール
        ├── 04-setup-runner.sh # actions-runner インストール & systemd 登録
        ├── 05-setup-maintenance.sh # ディスク容量監視・定期削除 cron
        ├── 06-setup-tailscale.sh # (オプション) Tailscale インストール
        └── run-all.sh        # VM 側ベーススクリプト一括実行
```

---

## ⚡ クイックスタート

### 1. 環境設定

`.env.example` をコピーして `.env` を作成し、必要に応じて設定を調整します。

```bash
cp .env.example .env
```

**.env 設定例**:
```ini
GCP_PROJECT_ID=cloud-execution-environment
GCP_REGION=us-west1
GCP_ZONE=us-west1-b
GCP_INSTANCE_NAME=agy-runner-vm
TARGET_REPOS=your-org/your-repo1,your-org/your-repo2
```

### 2. 管理コンソールの起動

引数なしで実行すると対話型メニューが起動します。

```bash
python manager.py
```

```
==================================================
    Antigravity on GCP Management Console        
==================================================
Project:  cloud-execution-environment
Instance: agy-runner-vm (us-west1-b)
--------------------------------------------------
1) Provision VM (e2-micro Always Free)
2) Run Full Setup (OS, Swap, Node, agy, Runners)
3) Authenticate agy (Interactive OAuth Login)
4) Connect via SSH (IAP Tunnel)
5) Check Status (VM & runner services)
6) Start VM
7) Stop VM
8) Delete VM
q) Exit
--------------------------------------------------
Select an option [1-8 / q]:
```

### 3. ステップバイステップ導入手順

#### Step 1: VM のプロビジョニング
メニュー `1`（または `python manager.py provision`）を選択。
- IAP 用ファイアウォールルール（`allow-ssh-ingress-from-iap`）を確認・作成。
- `e2-micro`、30GB 標準永続ディスク、Ubuntu 24.04 LTS、ネットワーク Standard Tier の VM を作成。

#### Step 2: 全体セットアップ
メニュー `2`（または `python manager.py setup`）を選択。
1. スクリプト群を VM の `/tmp/vm-scripts` に転送。
2. **CPU ゲートチェック (00)**: `pclmulqdq` 命令の有無を確認。
3. **OS・Swap 構成 (01)**: 2GB Swap 作成、OS パッケージ更新。
4. **Node.js & agy 導入 (02)**: Node.js 22 LTS、agy 1.5.25 固定、runner 専用ユーザー作成。
5. **GitHub CLI 導入 (03)**: `gh` CLI のセットアップ。
6. **定期メンテ cron 導入 (05)**: ディスク容量枯渇防止のクリーンアップスクリプトを登録。
7. **GitHub Runner 登録 (04)**:
   - 設定された各対象リポジトリ（`tool-survey-report`, `amazon-product-article` 等）の登録トークンを画面上で対話入力。
   - `actions-runner` をダウンロード、設定、systemd サービスとして自動起動。

#### Step 3: VM に SSH 接続し、手動で初回認証を設定（agy & gh）

ターミナルキー入力（矢印キーや Enter）の制御を安定させるため、SSH 接続後に VM 上で手動認証を行います。

1. **VM に SSH 接続する**:
   ```powershell
   python manager.py ssh
   ```

2. **runner 専用ユーザーに切り替える**:
   ```bash
   sudo -i -u runner
   ```

3. **Antigravity CLI (agy) の Google OAuth サインイン**:
   `agy` を引数なしで起動します。
   ```bash
   agy
   ```
   - キーボードの矢印キーで `1. Google OAuth` を選択し `Enter`。
   - 画面に表示された URL をブラウザで開き、ワンタイムコードを入力して承認します。
   - 承認完了後、動作確認を行います。
     ```bash
     agy models
     ```

4. **GitHub CLI (gh) の認証設定（PR 作成用）**:
   PR 作成時に本人のアカウントで PR を発行するため、`gh` CLI にログインします。

   - **方法 A: OAuth 認証（ブラウザ認証・手軽でおすすめ）**:
     ```bash
     gh auth login
     ```
     プロンプトに従い `GitHub.com` → `HTTPS` → `Yes`（Web browser）を選択し、表示されたワンタイムコード（8文字）をブラウザで入力して承認します。
   
   - **方法 B: fine-grained PAT 認証（権限を特定リポジトリのみに絞り込みたい場合）**:
     ```bash
     echo "<YOUR_FINE_GRAINED_PAT>" | gh auth login --with-token
     ```
     ※ PAT には対象リポジトリに対する `Contents` (R/W) および `Pull requests` (R/W) 権限が必要です。

   - ログイン状態を確認します:
     ```bash
     gh auth status
     exit  # runner ユーザーを抜ける
     exit  # SSH セッションを終了
     ```

> [!NOTE]
> **GitHub CLI の OAuth 認証と PAT の違いについて**:
> - **OAuth 認証 (`gh auth login`)**: アカウントの全リポジトリへのアクセス権が付与されますが、ブラウザのコード承認だけで即座に設定できます。個人開発環境であればこちらで全く問題ありません。
> - **Fine-grained PAT**: VM 侵害時の影響を「対象の2リポジトリのみ」「有効期限90日」に最小化できます。
> - **重要**: どちらの認証方式でも、作成された PR は本人のアカウント名義（`github.actor == aegisfleet`）となるため、後続の自動マージワークフロー（`pr-auto-merge` 等）は問題なく発火します（`GITHUB_TOKEN` を使わなければ大丈夫です）。

---

## 🛠 運用・保守ガイド

### 1. agy 実行時のベストプラクティス（ワークフロー内）
GitHub Actions のワークフロー内で agy を実行する際は、以下のパラメータを指定します。

```yaml
- name: Run Antigravity CLI
  run: |
    # ダミー SSH_CONNECTION を設定（ファイルトークン認証を保証）
    export SSH_CONNECTION="dummy 12345 127.0.0.1 22"
    export AGY_CLI_DISABLE_AUTO_UPDATE=true

    # stdin を閉じ、タイムアウト・トークン使用量出力を指定
    agy -p "${PROMPT_TEXT}" \
      --print-timeout 40m \
      --output-format json < /dev/null
```

### 2. PAT のローテーション（90日ごと）
1. GitHub で新しい fine-grained PAT を発行（Contents: R/W, Pull requests: R/W）。
2. `python manager.py ssh` で VM にログイン。
3. `sudo -i -u runner` に切り替え、`gh auth login --with-token` で更新。

### 3. VM の再起動耐性テスト
```bash
python manager.py status
# VM を再起動
python manager.py ssh
sudo reboot
# 数分後に状態確認 (runner サービスが自動復帰しているか確認)
python manager.py status
```

### 4. クォータと利用状況の確認
runner ユーザー上でモデルやクォータを確認できます。
```bash
sudo -i -u runner
agy models
```

### 5. 既存 VM のネットワーク Tier 切り替え（Premium → Standard）
Premium Tier で作成済みの VM は、アクセス設定を付け替えることで Standard Tier（下り月200GB無料）に切り替えられます。2026-12-11 に実機で検証済みです。
- runner が両方とも idle（`busy=false`）なのを確認してから実施する。
- `deleteAccessConfig` → `addAccessConfig`（`networkTier: STANDARD`）の順に実行する。エフェメラル IP は変わる。
- 切り替え中は runner が一時的に offline になるが、数分で自動再接続し online に戻る（サービス再起動は不要）。

---

## 📄 ライセンス

[MIT License](LICENSE)
