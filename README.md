# 🚀 n8n on Cloud Run with Supabase (Postgres)

この手順書は、Google Cloud Run に n8n をデプロイし、Supabase の Postgres（無料枠）を DB に利用して永続化するための実践的なガイドです。
実行履歴の保存方針を環境変数で制御する例も含めています。

## ✅ 前提

- GCP プロジェクト: `n8n-self`
- `gcloud` CLI がインストール済み
- Docker が利用可能
- Supabase アカウント作成済み

---

## 1. Supabase の準備

1. Supabase で新規プロジェクトを作成します。
2. プロジェクト画面の「Database → Connection string」を確認し、以下をメモしてください:
   - Host
   - Database
   - User
   - Password

例（接続文字列）:

```text
postgresql://<user>:<password>@db.<hash>.supabase.co:5432/postgres
```

## 2. GCP の設定

```bash
gcloud config set project n8n-self
gcloud services enable run.googleapis.com artifactregistry.googleapis.com
```

## 3. Artifact Registry を作成

```bash
gcloud artifacts repositories create n8n-repo \
  --repository-format=docker \
  --location=asia-northeast1
```

## 4. n8n イメージを登録

```bash
docker pull n8nio/n8n:latest
docker tag n8nio/n8n:latest asia-northeast1-docker.pkg.dev/n8n-self/n8n-repo/n8n:latest
docker push asia-northeast1-docker.pkg.dev/n8n-self/n8n-repo/n8n:latest
```

補足: Artifact Registry に push するには Docker の認証を行ってください。

```bash
gcloud auth configure-docker asia-northeast1-docker.pkg.dev
```

## 5. Cloud Run にデプロイ

以下のコマンド例でデプロイします。`<管理用PW>` と Supabase の接続情報は実環境の値に置き換えてください。

```bash
gcloud run deploy n8n \
  --image=asia-northeast1-docker.pkg.dev/n8n-self/n8n-repo/n8n:latest \
  --region=asia-northeast1 \
  --platform=managed \
  --allow-unauthenticated \
  --set-env-vars=N8N_BASIC_AUTH_ACTIVE=true \
  --set-env-vars=N8N_BASIC_AUTH_USER=admin \
  --set-env-vars=N8N_BASIC_AUTH_PASSWORD=<管理用PW> \
  --set-env-vars=DB_TYPE=postgresdb \
  --set-env-vars=DB_POSTGRESDB_HOST=<Supabase Host> \
  --set-env-vars=DB_POSTGRESDB_PORT=5432 \
  --set-env-vars=DB_POSTGRESDB_DATABASE=<Supabase Database> \
  --set-env-vars=DB_POSTGRESDB_USER=<Supabase User> \
  --set-env-vars=DB_POSTGRESDB_PASSWORD=<Supabase Password> \
  --set-env-vars=EXECUTIONS_DATA_SAVE_ON_SUCCESS=none \
  --set-env-vars=EXECUTIONS_DATA_SAVE_ON_ERROR=all \
  --set-env-vars=EXECUTIONS_DATA_PRUNE=true \
  --set-env-vars=EXECUTIONS_DATA_MAX_AGE=336
```

## 6. アクセス方法

デプロイ完了後に表示される URL（例: `https://<hash>-<region>.run.app`）にアクセスしてください。

- ユーザー名: `admin`
- パスワード: `<管理用PW>`

## ⚙️ 実行履歴制御の環境変数

- `EXECUTIONS_DATA_SAVE_ON_SUCCESS=none` — 成功した実行は保存しない
- `EXECUTIONS_DATA_SAVE_ON_ERROR=all` — 失敗した実行のみ保存する
- `EXECUTIONS_DATA_PRUNE=true` — 古い実行データを自動削除する
- `EXECUTIONS_DATA_MAX_AGE=336` — 保存する最大期間（時間、ここでは336時間=14日）

これらを設定することで、Supabase 無料枠（500MB）内で運用しやすくなりますが、使用状況によっては枠を超える可能性があります。

## ⚠️ 注意事項

- Supabase 無料枠: データベース 500MB、50,000 リクエスト/月（変更されることがあります）
- 本番運用する場合は Cloud SQL（Postgres 等）や Supabase の有料プランを検討してください。
- 機密情報（パスワード等）は環境変数に直接書かず、Secret Manager 等で管理することを推奨します。