# Bedrock ナレッジベースで既存の PostgreSQL をベクトルストアにする手順

## 最初に確認すること(重要)

Bedrock ナレッジベースがベクトルストアとして公式にサポートしているのは **Amazon Aurora PostgreSQL(RDS Data API 経由)** です。前提条件は、Aurora PostgreSQL クラスター、pgvector 0.5.0 以上、Data API の有効化、Secrets Manager のシークレットです。

**通常の RDS for PostgreSQL(非 Aurora)は、ナレッジベースのストアとして選択できないと思われます。** Data API は Aurora クラスターの機能であるためです。通常の RDS しかない場合は、次のいずれかになります。

- Aurora PostgreSQL へ移行する(スナップショットからの Aurora リードレプリカ作成など)
- RDS + pgvector を自前の RAG アプリ(LangChain 等)から使う(ナレッジベース機能ではなく、独自の取り込み処理が必要)

以下は **既存の Aurora PostgreSQL クラスター** を前提にした手順です。

## 前提条件

| 項目 | 要件 |
|---|---|
| エンジンバージョン | pgvector 0.5.0 以上を含むもの(PostgreSQL 16 以降すべて、15.4 以上、13.12 以上) |
| RDS Data API | クラスターで有効化 |
| 認証情報 | Secrets Manager のシークレット |

## 手順

### 1. Data API を有効化する
既存クラスターの設定変更で、RDS Data API を有効にします。クラスターの **ARN** を控えます。

### 2. pgvector をインストールする
マスターユーザーで接続し(RDS コンソールのクエリエディタでも可)、次を実行します。

```sql
CREATE EXTENSION IF NOT EXISTS vector;
SELECT extversion FROM pg_extension WHERE extname='vector';  -- 0.5.0以上を確認
```

### 3. スキーマ・ロールを作成する

```sql
CREATE SCHEMA bedrock_integration;
CREATE ROLE bedrock_user WITH PASSWORD '<password>' LOGIN;
GRANT ALL ON SCHEMA bedrock_integration TO bedrock_user;
```

### 4. テーブルを作成する(`bedrock_user` で実行)

```sql
CREATE TABLE bedrock_integration.bedrock_kb (
  id uuid PRIMARY KEY,
  embedding vector(1024),
  chunks text,
  metadata json,
  custom_metadata jsonb
);
```

`vector(n)` の次元数は埋め込みモデルに合わせます。

- Titan Text Embeddings v2: 1024 / 512 / 256
- Titan Multimodal v1.2: 1536
- Cohere Embed(Multilingual v3 含む): 1024

`custom_metadata` は、メタデータによるフィルタリングを使う場合に作成を推奨します。

### 5. インデックスを作成する

```sql
CREATE INDEX ON bedrock_integration.bedrock_kb USING hnsw (embedding vector_cosine_ops) WITH (ef_construction=256);
CREATE INDEX ON bedrock_integration.bedrock_kb USING gin (to_tsvector('simple', chunks));
CREATE INDEX ON bedrock_integration.bedrock_kb USING gin (custom_metadata);
```

`ef_construction=256` は pgvector 0.6.0 以上で推奨されています。

### 6. Secrets Manager にシークレットを作成する
`bedrock_user` のユーザー名とパスワードを、Aurora 用データベースシークレットとして登録し、**シークレット ARN** を控えます。

#### コンソールで作成する場合

1. AWS マネジメントコンソールで **Secrets Manager** を開きます。リージョンは Aurora クラスターと同じにします。
2. **[新しいシークレットを保存する]** を選択します。
3. **シークレットのタイプ** で **[Amazon RDS データベースの認証情報]** を選択します。
4. **認証情報** に次を入力します。
   - ユーザー名: `bedrock_user`
   - パスワード: 手順 3 の `CREATE ROLE` で指定したパスワード(一致していないと接続に失敗します)
5. **暗号化キー** は `aws/secretsmanager`(デフォルト)のままで構いません。
6. **データベース** の一覧から、対象の Aurora PostgreSQL クラスターを選択します。
7. **[次へ]** を選択し、**シークレットの名前** を入力します(例: `bedrock-kb-aurora-secret`)。
8. **[次へ]** を選択します。自動ローテーションは、まず無効のままで構いません。
9. 内容を確認して **[保存]** を選択します。
10. 作成したシークレットを開き、**シークレット ARN** をコピーします。手順 7 で使います。

#### AWS CLI で作成する場合

```bash
aws secretsmanager create-secret \
  --name bedrock-kb-aurora-secret \
  --description "Bedrock Knowledge Base 用の Aurora 接続情報" \
  --secret-string '{"username":"bedrock_user","password":"<password>"}'
```

出力された `ARN` を控えます。

#### 注意点

- 保存するのは、マスターユーザーではなく手順 3 で作成した `bedrock_user` です。
- Bedrock のサービスロールには、このシークレットに対する `secretsmanager:GetSecretValue` 権限が必要です。コンソールでナレッジベースを作成する際に、サービスロールを新規作成すると自動で付与されます。
- パスワードを後で変更する場合は、DB 側の `ALTER ROLE` とシークレットの値の両方を更新します。

### 7. ナレッジベースを作成する(Bedrock コンソール)
次の情報を入力します。

- クラスター ARN
- シークレット ARN
- データベース名(例: `postgres`)
- テーブル名(`bedrock_integration.bedrock_kb` のようにスキーマ修飾)
- 列名のマッピング(`id` / `chunks` / `embedding` / `metadata` / `custom_metadata`)

### 8. データソースを同期する
S3 などのデータソースを登録して取り込み(Sync)を実行します。ドキュメントはチャンク化・ベクトル化されてテーブルに保存されます。

## 補足

- Aurora のクイック作成機能を使うと、上記の準備を自動化できます。
- 新規構築なら、Terraform などでコード化する例もあります。

## 参考資料

- [Using Aurora PostgreSQL as a Knowledge Base for Amazon Bedrock](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.VectorDB.html)
- [Quick create an Aurora PostgreSQL Knowledge Base for Amazon Bedrock](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.quickcreatekb.html)
- [Multi-tenant vector search with Amazon Aurora PostgreSQL and Amazon Bedrock Knowledge Bases](https://aws.amazon.com/blogs/database/multi-tenant-vector-search-with-amazon-aurora-postgresql-and-amazon-bedrock-knowledge-bases/)
- [Don't Let Your LLM Wing It (Terraform 例)](https://dev.to/hugolesta/dont-let-your-llm-wing-it-building-a-knowledge-base-that-actually-knows-things-k2m)
