# open-quri を Amazon Bedrock で動かす手順書

open-quri（講座の質問対応チャットボット）は、OpenAI か Gemini の API で動きます。この手順書どおりに進めると、Amazon Bedrock でも動くようになります。

- 足すコードは、すべてこの文書の中にあります。ほかのファイルを受け取る必要はありません
- 教材のデータ（索引）は配布できないので、STEP 5 で各自が用意します
- 対象は open-quri の `a5110e8`（2026-12-22 時点の `main`）です

> **いまの状態（2026-12-22）**：実際の Bedrock で、索引の作り直し、起動、挨拶への回答まで通りました。**教材への質問は、ツールの呼び出し上限で止まる問題があり、まだ成功を確かめていません**（[STEP 10 のエラー対処](#10-2-ツールの上限で止まったとき)、[実施した記録](#実施した記録2026-12-22)）。

## 全体の流れ

| STEP | やること | できあがりの状態 |
|---|---|---|
| [1](#step-1道具をそろえる) | 道具をそろえる | 4 つのコマンドの版が条件を満たす |
| [2](#step-2aws-にログインする) | AWS にログインする | 自分のロール名が表示される |
| [3](#step-3bedrock-のモデルを呼べるか確かめる) | Bedrock のモデルを呼べるか確かめる | 返事の文章と `512` が表示される |
| [4](#step-4open-quri-と作業用のブランチを用意する) | open-quri と作業用のブランチを用意する | `bedrock` ブランチにいる |
| [5](#step-5教材の索引を用意する) | 教材の索引を用意する | 索引か、サンプル教材がある |
| [6](#step-6bedrock-用のコードを足す) | Bedrock 用のコードを足す | テストが通り、commit が 1 つできる |
| [7](#step-7設定を-bedrock-に切り替える) | 設定を Bedrock に切り替える | open-quri のコードからモデルを呼べる |
| [8](#step-8索引を-bedrock-用に作り直す) | 索引を Bedrock 用に作り直す | 索引のモデルが `amazon.titan-embed-text-v2:0` になる |
| [9](#step-9起動する) | 起動する | `LLM_PROVIDER=bedrock` と表示される |
| [10](#step-10質問を送って確かめる) | 質問を送って確かめる | 教材を検索した回答が返る |
| [11](#step-11止める元に戻す) | 止める・元に戻す | もとの設定で動く状態に戻る |

## 進め方の決まり

- どの STEP も、**事前の確認 → 実行 → 実行後の確認** の順に進めます。確認の結果が書いてあるとおりにならないときは、次に進まず、[うまくいかないとき](#うまくいかないとき)を見ます
- STEP 2 から STEP 9 までは、同じターミナルを使い続けます。開き直したときは、次の 2 行を実行してから続けます

  ```bash
  export AWS_PROFILE=lecture-practical-ai-engineering
  cd open-quri   # 自分が置いた場所に合わせる
  ```

- STEP 4 の途中からは、すべて open-quri のルート（`package.json` がある場所）で実行します
- `(cd apps/demo-api && ...)` の形のコマンドは、外側の `(` と `)` も含めてコピーします。`No such file or directory` と出たら、`pwd` で open-quri のルートにいるかを確かめます
- Windows では、WSL の中で実行します
- API キー、`.env` の中身、アカウント ID は、質問するときも貼らないでください

**費用**：Bedrock には、Gemini のような無料枠がありません。STEP 8 の索引の作り直しは、講座の索引（9,307 チャンク）で 1 回約 $0.021 でした（実測のトークン数から計算）。そのあとは、質問のたびに料金がかかります（[モデルと費用](#モデルと費用)）。

---

## STEP 1：道具をそろえる

### 事前の確認

```bash
git --version
uv --version
node -v
aws --version
type -a aws
```

| 道具 | 必要な版 | 足りないとき |
|---|---|---|
| git | 表示されればよい | [git-scm.com](https://git-scm.com/downloads) から入れる |
| uv | 0.12.10 以降 | 入っていれば `uv self update`、なければ [uv の手順](https://docs.astral.sh/uv/getting-started/installation/) |
| Node.js | v24 | [nodejs.org](https://nodejs.org/) から入れる。nvm を使っているなら `nvm install 24` のあと `nvm use 24` |
| AWS CLI | `aws-cli/2.22.0` 以降 | [AWS CLI の手順](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) |

`aws --version` が `SyntaxError` になるときや、`type -a aws` の 1 行目が `.venv/bin/aws` のときは、Python の仮想環境に入った別の `aws` が先に見つかっています。`deactivate` を実行して仮想環境から出ます。

### 実行

表の条件に足りないものだけを入れます。すべてそろっていれば、何もしません。

### 実行後の確認

ターミナルを開き直し、事前の確認と同じ 5 つのコマンドをもう一度実行します。すべて表の条件を満たせば、STEP 2 に進みます。

---

## STEP 2：AWS にログインする

### 事前の確認

```bash
aws configure list-profiles
env | grep -c '^AWS_ACCESS_KEY_ID='
```

- 1 つ目：`lecture-practical-ai-engineering` が一覧にあること。なければ、第7回の演習資料（`lectures/07/problem.md`）の STEP 1 の手順 1 で作ります
- 2 つ目：`0` と出ること。`1` なら、別の認証情報が優先されてしまうので、`unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN` を実行します

講座のアカウントを使わない人は、以降の `lecture-practical-ai-engineering` を、自分のプロファイル名に読み替えます。

### 実行

```bash
export AWS_PROFILE=lecture-practical-ai-engineering
aws sso login --use-device-code
```

表示された URL をブラウザで開き、表示されたコードを入力して許可します。

### 実行後の確認

```bash
aws sts get-caller-identity --query Arn --output text | cut -d/ -f2
```

`AWSReservedSSO_Student_` で始まる名前が出れば、STEP 3 に進みます（自分のアカウントなら、自分のロール名が出ます）。

---

## STEP 3：Bedrock のモデルを呼べるか確かめる

ここで呼べなければ、この先に進んでも動きません。コードを変える前に確かめます。

### 事前の確認

```bash
echo "$AWS_PROFILE"
```

STEP 2 で設定したプロファイル名が出ること。空なら、STEP 2 の「実行」に戻ります。

### 実行

回答を作るモデル（Amazon Nova 2 Lite）を呼びます。

```bash
aws bedrock-runtime converse --region us-east-1 \
  --model-id us.amazon.nova-2-lite-v1:0 \
  --messages '[{"role":"user","content":[{"text":"Hello"}]}]' \
  --query 'output.message.content[0].text' --output text
```

検索用の埋め込みを作るモデル（Amazon Titan Text Embeddings V2）を呼び、結果を一時ファイルに書きます。

```bash
TITAN_OUT="$(mktemp)"
aws bedrock-runtime invoke-model --region us-east-1 \
  --model-id amazon.titan-embed-text-v2:0 \
  --cli-binary-format raw-in-base64-out \
  --body '{"inputText":"テスト","dimensions":512}' "$TITAN_OUT"
```

### 実行後の確認

- 1 つ目のコマンドで、返事の文章が表示されていること
- 2 つ目の結果は、次のコマンドで `512` と出ること

```bash
uv run --no-project python -c "import json, sys; print(len(json.load(open(sys.argv[1]))['embedding']))" "$TITAN_OUT"
rm "$TITAN_OUT"
```

両方できたら、STEP 4 に進みます。`AccessDeniedException` と出たら、ここで止めます。自分では直せないことが多いので、[うまくいかないとき](#うまくいかないとき)と[必要な権限](#必要な権限管理者に渡す情報)を見て、アカウントの管理者に相談します。

第7回で `us.amazon.nova-lite-v1:0` を呼べた人も、ここで使うモデルは別のものなので、もう一度確かめてください。

---

## STEP 4：open-quri と作業用のブランチを用意する

### 事前の確認

**open-quri がまだない人**は、この確認を飛ばして「実行」の 1 に進みます。

**第9回の演習などで、すでに動かしている人**は、open-quri のルートで次を実行します。

```bash
git branch --show-current
git status --short
git branch --list bedrock
```

- 1 つ目：いまのブランチ名です。STEP 11 で戻るときに使うので、控えておきます
- 2 つ目：何も出ないこと。何か出たら、保存していない変更があります。`git stash push -m "bedrock の前"` で退避します
- 3 つ目：何も出ないこと。`bedrock` と出たら、同じ名前のブランチがすでにあります。以降の `bedrock` を別の名前にします

### 実行

1. open-quri がまだない人だけ、取得して画面の依存を入れます

   ```bash
   git clone https://github.com/matsuolab/open-quri.git
   cd open-quri
   corepack enable
   pnpm install --frozen-lockfile --filter 'learning-app...'
   ```

   `Corepack is about to download ...` と聞かれたら、`Y` を入力して進めます。

2. 全員、決まった版から作業用のブランチを作ります

   ```bash
   git fetch https://github.com/matsuolab/open-quri.git main
   git switch -c bedrock a5110e8
   ```

### 実行後の確認

```bash
git branch --show-current
git rev-parse --short=7 HEAD
test -d node_modules && echo "node_modules: OK"
```

`bedrock`、`a5110e8`、`node_modules: OK` の 3 行が出れば、STEP 5 に進みます。

---

## STEP 5：教材の索引を用意する

索引は、教材の本文と埋め込みを入れた `index.sqlite` です。教材の権利を守るため、配布はしません。次のどちらかで用意します。

| | 向いている人 | 用意するもの |
|---|---|---|
| **A** | 講座の受講生 | 第9回の演習資料（`lectures/09/problem.md`）にある Google Drive から、自分でダウンロードした zip |
| **B** | A の zip を見られない人、先に動くことだけ確かめたい人 | この文書のサンプル教材（自分の教材に替えてもよい） |

### 事前の確認

```bash
ls -l apps/demo-api/data/
```

- `index.sqlite` がすでにある：用意は済んでいます。「実行後の確認」の A に進みます
- `No such file or directory`、または `index.sqlite` がない：「実行」に進みます

### 実行

**A の人**：zip を展開します。zip のパスは、ダウンロードした場所に合わせます。`aie-index-openai.zip` でもかまいません（使うのは本文だけで、埋め込みは STEP 8 で作り直します）。

```bash
unzip ~/Downloads/aie-index-gemini.zip -d apps/demo-api
```

**B の人**：サンプル教材を 1 つ作ります。

```bash
mkdir -p apps/demo-api/data/materials
cat > apps/demo-api/data/materials/manifest.json <<'EOF'
{
  "courses": [
    {
      "slug": "sample",
      "title": "サンプル講座",
      "lectures": [
        {
          "slug": "perceptron",
          "title": "パーセプトロン",
          "materials": [{ "title": "パーセプトロンの要点", "file": "perceptron.md" }]
        }
      ]
    }
  ]
}
EOF
cat > apps/demo-api/data/materials/perceptron.md <<'EOF'
# パーセプトロンの要点

パーセプトロンは、複数の入力にそれぞれ重みを掛けて足し合わせ、その合計がしきい値を超えたら 1、超えなければ 0 を出力するモデルです。

1 つのパーセプトロンで表せるのは、直線で分けられる問題だけです。AND と OR は表せますが、XOR は表せません。

パーセプトロンを層にして重ねると、XOR のように直線で分けられない問題も表せるようになります。
EOF
```

### 実行後の確認

**A の人**：

```bash
uv run --no-project python -c "
import glob, sqlite3
for path in sorted(glob.glob('apps/demo-api/data/index*.sqlite')):
    db = sqlite3.connect(f'file:{path}?mode=ro', uri=True)
    meta = dict(db.execute('SELECT key, value FROM index_meta'))
    count, size = db.execute('SELECT count(*), max(length(embedding)) FROM chunks').fetchone()
    print(path.split('/')[-1], '|', meta.get('embedding_model', '作りかけ'), '|', (size or 0) // 4, '次元 |', count, 'チャンク')
"
```

次のように出れば、STEP 6 に進みます（OpenAI の zip なら `text-embedding-3-large | 3072 次元`）。

```text
index.sqlite | gemini-embedding-001 | 768 次元 | 9307 チャンク
```

**B の人**：次の結果が `manifest.json` と `perceptron.md` の 2 つになれば、STEP 6 に進みます。

```bash
uv run --no-project python -m json.tool apps/demo-api/data/materials/manifest.json > /dev/null && ls apps/demo-api/data/materials
```

---

## STEP 6：Bedrock 用のコードを足す

変えるのは `apps/demo-api` の中だけです。

| ファイル | 変えること |
|---|---|
| `pyproject.toml` | Bedrock 用の依存（`boto3`）を足す |
| `src/config.py` | `LLM_PROVIDER=bedrock` と AWS の設定項目を足す |
| `src/infrastructure/embeddings.py` | Titan で埋め込みを作る処理を足す |
| `src/infrastructure/llm_provider.py` | Bedrock で回答を作る処理と、認証情報の確認を足す |
| `src/main.py` | 起動時に AWS の認証情報を確かめる |
| `scripts/reembed_index.py`（新規） | 索引の埋め込みだけを作り直す |
| `tests/test_check_settings_script.py` | 選べる値の表示に `bedrock` を足す |

### 6-1. 差分をファイルに保存する

**事前の確認**

```bash
git branch --show-current
git status --short
```

`bedrock` とだけ出ること（2 つ目は何も出ない）。

**実行**

次のブロックを**最初の行から最後の `PATCH` まで**まとめてコピーし、ターミナルに貼り付けます。差分は、リポジトリの外の `~/bedrock-code.patch` に保存されます。

```bash
cat > ~/bedrock-code.patch <<'PATCH'
diff --git a/apps/demo-api/pyproject.toml b/apps/demo-api/pyproject.toml
index dde3e17..31d37ca 100644
--- a/apps/demo-api/pyproject.toml
+++ b/apps/demo-api/pyproject.toml
@@ -12,6 +12,7 @@ dependencies = [
     "pydantic-settings==2.14.1",
     "openai>=2.0.0",
     "google-genai>=2.34.0",
+    "pydantic-ai-slim[bedrock]>=2.63.0,<3.0.0",
     "tiktoken>=0.5.0",
 ]

diff --git a/apps/demo-api/scripts/reembed_index.py b/apps/demo-api/scripts/reembed_index.py
new file mode 100644
index 0000000..46d3c6f
--- /dev/null
+++ b/apps/demo-api/scripts/reembed_index.py
@@ -0,0 +1,77 @@
+"""配布された索引（index.sqlite）の埋め込みだけを、いまの LLM_PROVIDER で作り直す CLI
+
+使い方（apps/demo-api から）:
+
+    LLM_PROVIDER=bedrock uv run python scripts/reembed_index.py \\
+        --input data/index.sqlite --output data/index-bedrock.sqlite
+
+配布の zip には教材の原文が入っておらず build_index.py を使えないため、索引に残っている
+チャンクの本文（chunks.chunk_text）から埋め込みを作る。入力の索引は書き換えない。
+"""
+
+import argparse
+import asyncio
+import sqlite3
+import sys
+from pathlib import Path
+
+# scripts/ から直接実行できるよう、apps/demo-api をパスに追加する
+sys.path.insert(0, str(Path(__file__).resolve().parent.parent))
+
+from src.config import AgentSettings  # noqa: E402
+from src.infrastructure.embeddings import Embedder  # noqa: E402
+from src.infrastructure.index_db import connect_index  # noqa: E402
+from src.infrastructure.llm_provider import create_llm_provider  # noqa: E402
+from src.infrastructure.retrieval.sqlite_retriever import _embedding_to_blob  # noqa: E402
+
+_BATCH_SIZE = 96
+
+
+async def reembed_index(source: Path, output: Path, embedder: Embedder) -> int:
+    """source の写しを output に作り、全チャンクの埋め込みを embedder のものに置き換える"""
+    # 途中で失敗した索引を output に残さないよう、別名で作り終えてから置き換える
+    partial = output.with_name(output.name + ".partial")
+    partial.unlink(missing_ok=True)
+    source_conn = connect_index(source)
+    conn = sqlite3.connect(partial)
+    try:
+        source_conn.backup(conn)
+        rows = conn.execute("SELECT id, chunk_text FROM chunks ORDER BY id").fetchall()
+        for start in range(0, len(rows), _BATCH_SIZE):
+            batch = rows[start : start + _BATCH_SIZE]
+            vectors = await embedder.embed_batch([text for _, text in batch])
+            conn.executemany(
+                "UPDATE chunks SET embedding = ? WHERE id = ?",
+                [(_embedding_to_blob(v), i) for (i, _), v in zip(batch, vectors, strict=True)],
+            )
+            print(f"\r{start + len(batch)}/{len(rows)}", end="", file=sys.stderr)
+        conn.executemany(
+            "UPDATE index_meta SET value = ? WHERE key = ?",
+            [
+                (embedder.model.name, "embedding_model"),
+                (str(embedder.model.dimensions), "embedding_dimensions"),
+            ],
+        )
+        conn.commit()
+    finally:
+        conn.close()
+        source_conn.close()
+    partial.replace(output)
+    return len(rows)
+
+
+def main(argv: list[str] | None = None) -> int:
+    parser = argparse.ArgumentParser(description="索引の埋め込みだけを作り直す")
+    parser.add_argument("--input", type=Path, required=True, help="もとの index.sqlite")
+    parser.add_argument("--output", type=Path, required=True, help="生成する index.sqlite")
+    args = parser.parse_args(argv)
+    if args.input.resolve() == args.output.resolve():
+        parser.error("--input と --output には別のファイルを指定してください")
+    embedder = create_llm_provider(AgentSettings()).create_embedder()
+    count = asyncio.run(reembed_index(args.input, args.output, embedder))
+    print(f"\n{count} チャンクを {embedder.model.name} で作り直しました: {args.output}")
+    return 0
+
+
+if __name__ == "__main__":
+    raise SystemExit(main())
diff --git a/apps/demo-api/src/config.py b/apps/demo-api/src/config.py
index 1efb3f9..80cba19 100644
--- a/apps/demo-api/src/config.py
+++ b/apps/demo-api/src/config.py
@@ -5,7 +5,7 @@ from typing import Literal
 from pydantic_settings import BaseSettings

 # チャット応答と質問の埋め込みに使う API の提供元。索引を作るときにも同じ値を使う
-LlmProviderName = Literal["openai", "gemini"]
+LlmProviderName = Literal["openai", "gemini", "bedrock"]


 class AgentSettings(BaseSettings):
@@ -14,6 +14,10 @@ class AgentSettings(BaseSettings):
     llm_provider: LlmProviderName = "openai"
     openai_api_key: str = ""
     gemini_api_key: str = ""
+    # LLM_PROVIDER=bedrock のときに使う。空の項目は boto3 の既定の探し方に任せる
+    aws_region: str = "us-east-1"
+    aws_profile: str = ""
+    aws_bearer_token_bedrock: str = ""
     answer_agent_model_name: str = ""
     index_db_path: str = "data/index.sqlite"
     chat_db_path: str = "data/chat.sqlite"
@@ -31,12 +35,15 @@ class AgentSettings(BaseSettings):

         Raises:
             RuntimeError: そのキーが未設定の場合（設定方法を案内する）
+            ValueError: API キーを使わない提供元（bedrock）の場合
         """
         match self.llm_provider:
             case "openai":
                 api_key, env_name, placeholder = self.openai_api_key, "OPENAI_API_KEY", "openai"
             case "gemini":
                 api_key, env_name, placeholder = self.gemini_api_key, "GEMINI_API_KEY", "gemini"
+            case "bedrock":
+                raise ValueError("bedrock は API キーではなく AWS の認証情報を使います")
         if not api_key:
             raise RuntimeError(
                 f"{env_name} が設定されていません（LLM_PROVIDER={self.llm_provider}）。\n"
diff --git a/apps/demo-api/src/infrastructure/embeddings.py b/apps/demo-api/src/infrastructure/embeddings.py
index 552ee23..6f4cb8b 100644
--- a/apps/demo-api/src/infrastructure/embeddings.py
+++ b/apps/demo-api/src/infrastructure/embeddings.py
@@ -10,12 +10,15 @@ from typing import Literal, Protocol
 from google import genai
 from google.genai import types
 from openai import AsyncOpenAI
+from pydantic_ai.embeddings.bedrock import BedrockEmbeddingModel, BedrockEmbeddingSettings
+from pydantic_ai.providers.bedrock import BedrockProvider

 from src.infrastructure.index_db import EmbeddingModel

 OPENAI_EMBEDDING_MODEL = EmbeddingModel(name="text-embedding-3-large", dimensions=3072)
 # 総当たりのコサイン類似度を Python で計算するため、既定の 3072 次元より小さい 768 次元にする
 GEMINI_EMBEDDING_MODEL = EmbeddingModel(name="gemini-embedding-001", dimensions=768)
+BEDROCK_EMBEDDING_MODEL = EmbeddingModel(name="amazon.titan-embed-text-v2:0", dimensions=512)


 class Embedder(Protocol):
@@ -86,3 +89,28 @@ class GeminiEmbedder:
         if resp.embeddings is None:
             raise ValueError("Gemini API の応答に埋め込みが含まれていません")
         return [list(e.values or []) for e in resp.embeddings]
+
+
+class BedrockEmbedder:
+    """Amazon Bedrock（Titan Text Embeddings V2）による Embedder 実装
+
+    Titan は 1 回の呼び出しで 1 テキストしか受け取らないため、embed_batch は
+    pydantic-ai が 1 件ずつに分けて並列に呼ぶ（既定で同時 5 件）。
+    """
+
+    model = BEDROCK_EMBEDDING_MODEL
+
+    def __init__(self, provider: BedrockProvider):
+        self._client = BedrockEmbeddingModel(
+            self.model.name,
+            provider=provider,
+            settings=BedrockEmbeddingSettings(dimensions=self.model.dimensions),
+        )
+
+    async def embed(self, text: str) -> list[float]:
+        result = await self._client.embed(text, input_type="query")
+        return list(result.embeddings[0])
+
+    async def embed_batch(self, texts: list[str]) -> list[list[float]]:
+        result = await self._client.embed(texts, input_type="document")
+        return [list(e) for e in result.embeddings]
diff --git a/apps/demo-api/src/infrastructure/llm_provider.py b/apps/demo-api/src/infrastructure/llm_provider.py
index 5d778aa..edd75c3 100644
--- a/apps/demo-api/src/infrastructure/llm_provider.py
+++ b/apps/demo-api/src/infrastructure/llm_provider.py
@@ -6,16 +6,25 @@

 from typing import Protocol

+import boto3
+from botocore.exceptions import BotoCoreError, ClientError
 from google import genai
 from pydantic_ai.models import Model
+from pydantic_ai.models.bedrock import BedrockConverseModel
 from pydantic_ai.models.google import GoogleModel
+from pydantic_ai.providers.bedrock import BedrockProvider
 from pydantic_ai.providers.google import GoogleProvider
 from quri_chat_core.domain.model_policy import ModelPolicy
 from quri_chat_core.infrastructure.agent_factory import create_openai_model
 from quri_chat_core.infrastructure.config import OpenAICredentials, build_async_openai_client

 from src.config import AgentSettings
-from src.infrastructure.embeddings import Embedder, GeminiEmbedder, OpenAIEmbedder
+from src.infrastructure.embeddings import (
+    BedrockEmbedder,
+    Embedder,
+    GeminiEmbedder,
+    OpenAIEmbedder,
+)


 class LlmProvider(Protocol):
@@ -56,15 +65,64 @@ class GeminiLlmProvider:
         return GeminiEmbedder(self._client)


+class BedrockLlmProvider:
+    """Amazon Bedrock（bedrock-runtime）で応答と埋め込みを作る"""
+
+    def __init__(self, provider: BedrockProvider):
+        self._provider = provider
+
+    def create_chat_model(self, model_name: str) -> Model:
+        return BedrockConverseModel(model_name, provider=self._provider)
+
+    def create_embedder(self) -> Embedder:
+        return BedrockEmbedder(self._provider)
+
+
+def ensure_aws_credentials(settings: AgentSettings) -> None:
+    """Bedrock を呼ぶための認証情報が、いま使える状態かを確かめる。
+
+    SSO の期限切れは最初の質問まで表に出ないため、起動時に取り出して確かめる。
+
+    Raises:
+        RuntimeError: 認証情報が見つからないか、期限が切れている場合
+    """
+    if settings.aws_bearer_token_bedrock:
+        return
+    try:
+        credentials = boto3.Session(profile_name=settings.aws_profile or None).get_credentials()
+        if credentials is not None:
+            credentials.get_frozen_credentials()
+            return
+        reason = "認証情報が見つかりません"
+    except (BotoCoreError, ClientError) as e:
+        reason = str(e)
+    raise RuntimeError(
+        f"AWS の認証情報を使えません（LLM_PROVIDER=bedrock）: {reason}\n"
+        "`aws sso login` でログインし直すか、.env ファイルに以下を設定してください:\n"
+        "  AWS_PROFILE=<プロファイル名>"
+    )
+
+
+def _create_bedrock_provider(settings: AgentSettings) -> BedrockProvider:
+    if settings.aws_bearer_token_bedrock:
+        return BedrockProvider(
+            api_key=settings.aws_bearer_token_bedrock, region_name=settings.aws_region
+        )
+    return BedrockProvider(
+        region_name=settings.aws_region, profile_name=settings.aws_profile or None
+    )
+
+
 def create_llm_provider(settings: AgentSettings) -> LlmProvider:
     """LLM_PROVIDER に応じた LlmProvider を作る。

     Raises:
         RuntimeError: LLM_PROVIDER に対応する API キーが未設定の場合
     """
-    api_key = settings.require_api_key()
     match settings.llm_provider:
         case "openai":
-            return OpenAILlmProvider(api_key)
+            return OpenAILlmProvider(settings.require_api_key())
         case "gemini":
-            return GeminiLlmProvider(genai.Client(api_key=api_key))
+            return GeminiLlmProvider(genai.Client(api_key=settings.require_api_key()))
+        case "bedrock":
+            return BedrockLlmProvider(_create_bedrock_provider(settings))
diff --git a/apps/demo-api/src/main.py b/apps/demo-api/src/main.py
index b95ff3b..8626034 100644
--- a/apps/demo-api/src/main.py
+++ b/apps/demo-api/src/main.py
@@ -20,7 +20,11 @@ from src.config import AgentSettings, LlmProviderName
 from src.infrastructure.catalog_query_service import CatalogQueryService
 from src.infrastructure.chat_db import init_chat_db
 from src.infrastructure.index_db import connect_index, ensure_index_embedding_model
-from src.infrastructure.llm_provider import LlmProvider, create_llm_provider
+from src.infrastructure.llm_provider import (
+    LlmProvider,
+    create_llm_provider,
+    ensure_aws_credentials,
+)
 from src.infrastructure.repositories.thread_repository import SqliteThreadRepository
 from src.infrastructure.retrieval.sqlite_retriever import (
     SqliteKeywordRetriever,
@@ -38,6 +42,7 @@ from src.presentation.streaming.chat import router as chat_router
 _EXAMPLE_MODEL_NAMES: dict[LlmProviderName, str] = {
     "openai": "gpt-5.6-luna",
     "gemini": "gemini-3.5-flash-lite（Gemini API の無料枠で使える）",
+    "bedrock": "us.amazon.nova-2-lite-v1:0",
 }


@@ -47,7 +52,10 @@ def validate_settings(settings: AgentSettings) -> None:
     Raises:
         RuntimeError: 必須設定が未設定の場合
     """
-    settings.require_api_key()
+    if settings.llm_provider == "bedrock":
+        ensure_aws_credentials(settings)
+    else:
+        settings.require_api_key()
     if not settings.answer_agent_model_name:
         raise RuntimeError(
             "ANSWER_AGENT_MODEL_NAME が設定されていません。\n"
diff --git a/apps/demo-api/tests/test_check_settings_script.py b/apps/demo-api/tests/test_check_settings_script.py
index 50f9e25..70fb9c7 100644
--- a/apps/demo-api/tests/test_check_settings_script.py
+++ b/apps/demo-api/tests/test_check_settings_script.py
@@ -92,4 +92,4 @@ class TestCheckSettingsScript:
         out = capsys.readouterr().out
         assert exit_code == 1
         assert "LLM_PROVIDER" in out
-        assert "'openai' or 'gemini'" in out
+        assert "'openai', 'gemini' or 'bedrock'" in out
PATCH
```

**実行後の確認**

```bash
git hash-object ~/bedrock-code.patch
git apply --check ~/bedrock-code.patch && echo "当てられます"
```

- 1 つ目：`40078b9731434f4995dd0ada8082279378a06f04` と一致すること
- 2 つ目：`当てられます` と出ること

一致しないときは、コピーが途中で切れたか、空白が変わっています。もう一度貼り付けます。何度も失敗するなら、エディターで `~/bedrock-code.patch` を開き、`diff --git` の行から `PATCH` の 1 つ前の行までを貼り付けて保存します。

### 6-2. 差分を当てる

**事前の確認**：6-1 で `当てられます` と出ていること。

**実行**

```bash
git apply ~/bedrock-code.patch
```

**実行後の確認**

```bash
git status --short
```

次の 7 行が出ること。

```text
 M apps/demo-api/pyproject.toml
 M apps/demo-api/src/config.py
 M apps/demo-api/src/infrastructure/embeddings.py
 M apps/demo-api/src/infrastructure/llm_provider.py
 M apps/demo-api/src/main.py
 M apps/demo-api/tests/test_check_settings_script.py
?? apps/demo-api/scripts/reembed_index.py
```

### 6-3. 依存を入れて、テストを流す

**事前の確認**

```bash
grep -n 'pydantic-ai-slim\[bedrock\]' apps/demo-api/pyproject.toml
```

1 行出ること。

**実行**

```bash
uv lock
uv sync --all-packages --all-extras
```

**実行後の確認**

```bash
uv run --no-sync python -c "import boto3; print('boto3', boto3.__version__)"
(cd apps/demo-api && uv run --no-sync pytest -q 2>&1 | tail -n 3)
```

`boto3` の版と、`223 passed` が出ること（テストは 1〜2 分かかります）。`failed` が 1 つでもあれば、先に進みません。

### 6-4. 変更を手元に commit する

STEP 11 で元のブランチに戻れるように、手元のブランチに残します。**push はしません。**

**事前の確認**

```bash
git status --short
```

6-2 の 7 行に `M uv.lock` を足した 8 行だけであること。

**実行**

```bash
git add apps/demo-api/pyproject.toml apps/demo-api/src apps/demo-api/scripts/reembed_index.py \
  apps/demo-api/tests/test_check_settings_script.py uv.lock
git commit -m "feat: LLM_PROVIDER に bedrock を足す"
```

**実行後の確認**

```bash
git status --short
git log --oneline -n 2
```

1 つ目は何も出ず、2 つ目の 1 行目が今の commit、2 行目が `a5110e8` なら、STEP 7 に進みます。

---

## STEP 7：設定を Bedrock に切り替える

### 事前の確認

```bash
ls apps/demo-api/.env
git check-ignore apps/demo-api/.env apps/demo-api/.env.before-bedrock.local
env | grep -E '^(LLM_PROVIDER|ANSWER_AGENT_MODEL_NAME|INDEX_DB_PATH)='
```

- 1 つ目：`apps/demo-api/.env` と出ること。`No such file or directory` なら、`cp apps/demo-api/.env.example apps/demo-api/.env` で作ります
- 2 つ目：2 つのパスがそのまま出ること（commit されないファイルだという確認です）
- 3 つ目：何も出ないこと。何か出たら、`.env` よりそちらが優先されるので、`unset LLM_PROVIDER ANSWER_AGENT_MODEL_NAME INDEX_DB_PATH` を実行します

### 実行

1. いまの設定を控えます

   ```bash
   cp apps/demo-api/.env apps/demo-api/.env.before-bedrock.local
   ```

2. `apps/demo-api/.env` をエディターで開きます。`LLM_PROVIDER=` の行、キーの行（`OPENAI_API_KEY=` か `GEMINI_API_KEY=`）、`ANSWER_AGENT_MODEL_NAME=` の行を消し、代わりに次の 4 行を書いて保存します。`QURI_TRACE` の行は残します

   ```text
   LLM_PROVIDER=bedrock
   AWS_PROFILE=lecture-practical-ai-engineering
   AWS_REGION=us-east-1
   ANSWER_AGENT_MODEL_NAME=us.amazon.nova-2-lite-v1:0
   ```

### 実行後の確認

まず、設定が読めていることを確かめます（キーは表示しません）。

```bash
(cd apps/demo-api && uv run --no-sync python -c "
from src.config import AgentSettings
s = AgentSettings()
print(s.llm_provider, s.aws_profile, s.aws_region, s.answer_agent_model_name, s.quri_trace)
")
(cd apps/demo-api && uv run --no-sync python scripts/check_settings.py)
```

次の 2 行が出ること。

```text
bedrock lecture-practical-ai-engineering us-east-1 us.amazon.nova-2-lite-v1:0 True
bedrock
```

次に、open-quri のコードから 2 つのモデルを呼べることを確かめます。

```bash
(cd apps/demo-api && PYDANTIC_AI_NO_BANNER=1 uv run --no-sync python -c "
import asyncio
from pydantic_ai import Agent
from src.config import AgentSettings
from src.infrastructure.llm_provider import create_llm_provider

async def main():
    s = AgentSettings()
    provider = create_llm_provider(s)
    print('埋め込み:', len(await provider.create_embedder().embed('テスト')), '次元')
    agent = Agent(provider.create_chat_model(s.answer_agent_model_name))
    async with agent.run_stream('「OK」とだけ答えてください') as r:
        print('回答:', await r.get_output())

asyncio.run(main())
")
```

`埋め込み: 512 次元` と、`回答:` に続く返事が出れば、STEP 8 に進みます。STEP 3 が通ったのに `回答:` だけが失敗するときは、ストリーミングの権限（`bedrock:InvokeModelWithResponseStream`）が足りません。

---

## STEP 8：索引を Bedrock 用に作り直す

検索は、質問と教材を**同じモデル**の埋め込みで比べます。Gemini や OpenAI で作った索引のままでは起動しないので、埋め込みを作り直します。もとの索引は書き換えません。

### 8-1. 新しい索引を作る

**事前の確認**

```bash
ls -l apps/demo-api/data/
df -h apps/demo-api/data
```

- STEP 5 の A の人は `index.sqlite`、B の人は `materials` があること
- 空き容量（`Avail`）が、`index.sqlite` の 3 倍以上あること

**実行**

A の人（講座の索引から作り直す）。進み具合が `96/9307` のように表示されます。

```bash
(cd apps/demo-api && uv run --no-sync python scripts/reembed_index.py \
  --input data/index.sqlite --output data/index-bedrock.sqlite)
```

B の人（サンプル教材から作る）。

```bash
(cd apps/demo-api && uv run --no-sync python scripts/build_index.py \
  --materials-dir data/materials --output data/index-bedrock.sqlite)
```

**実行後の確認**

```bash
uv run --no-project python -c "
import glob, sqlite3
for path in sorted(glob.glob('apps/demo-api/data/index*.sqlite')):
    db = sqlite3.connect(f'file:{path}?mode=ro', uri=True)
    meta = dict(db.execute('SELECT key, value FROM index_meta'))
    count, size = db.execute('SELECT count(*), max(length(embedding)) FROM chunks').fetchone()
    print(path.split('/')[-1], '|', meta.get('embedding_model', '作りかけ'), '|', (size or 0) // 4, '次元 |', count, 'チャンク')
"
```

A の人は次のように出て、**2 つのチャンク数が同じ**であること。B の人は `index-bedrock.sqlite` の 1 行だけが出ること。

```text
index-bedrock.sqlite | amazon.titan-embed-text-v2:0 | 512 次元 | 9307 チャンク
index.sqlite | gemini-embedding-001 | 768 次元 | 9307 チャンク
```

### 8-2. 索引を入れ替える

**事前の確認**

8-1 の確認の結果で、次の 2 つを見ます。

- `index-bedrock.sqlite` の行が `amazon.titan-embed-text-v2:0 | 512 次元` であること。行がない、または `作りかけ` なら、入れ替えずに 8-1 の「実行」をやり直します
- `index.sqlite` のモデルが `amazon.titan-embed-text-v2:0` **ではない**こと。すでにそうなら、入れ替えは済んでいるので STEP 9 に進みます（B の人は、`index.sqlite` の行がなくてかまいません）

**実行**

A の人だけ、もとの索引を別の名前で残します。

```bash
mv -n apps/demo-api/data/index.sqlite apps/demo-api/data/index-before-bedrock.sqlite
```

全員、新しい索引を置きます。

```bash
mv apps/demo-api/data/index-bedrock.sqlite apps/demo-api/data/index.sqlite
```

**実行後の確認**

8-1 の「実行後の確認」のコマンドを、もう一度実行します。`index.sqlite` の行が `amazon.titan-embed-text-v2:0 | 512 次元` なら、STEP 9 に進みます。A の人は、`index-before-bedrock.sqlite` の行がもとのモデルのままであることも確かめます。

---

## STEP 9：起動する

### 事前の確認

```bash
aws sts get-caller-identity --query Arn --output text | cut -d/ -f2
curl --noproxy '*' -s -o /dev/null -w '%{http_code}\n' http://localhost:8001/health
curl --noproxy '*' -s -o /dev/null -w '%{http_code}\n' http://localhost:5173/
```

- 1 つ目：STEP 2 と同じロール名が出ること。エラーなら、ログインの期限切れです。`aws sso login --use-device-code` でログインし直します
- 2 つ目と 3 つ目：どちらも `000`（まだ何も動いていない）と出ること。`200` などが出たら、前に起動した `pnpm dev` が残っています。そのターミナルで **Ctrl+C** を押して止めます

### 実行

```bash
pnpm dev
```

### 実行後の確認

1. `pnpm dev` のターミナルに、次の行が出ること

   ```text
   demo-api (http://localhost:8001, LLM_PROVIDER=bedrock) と learning-app を起動します...
   ```

   「モックモードで起動します」と出たら、Bedrock では動いていません。その下に表示される理由を直して、起動し直します。

2. **別のターミナル**を開き、次を実行します

   ```bash
   curl --noproxy '*' -s http://localhost:8001/health
   ```

   `{"status":"healthy","service":"quri-demo-api"}` と出れば、STEP 10 に進みます。

---

## STEP 10：質問を送って確かめる

### 事前の確認

STEP 9 の `pnpm dev` が動いたままで、ブラウザで http://localhost:5173 を開くと画面が出ること。

### 実行

新しいスレッドで、教材に答えがある質問を 1 つ送ります。

- A の人の例：`演習用のブランチを作り直したいときのコマンドは？`
- B の人の例：`パーセプトロンで XOR を表せますか？`

### 実行後の確認

まず、画面に回答が返っていること。次に、別のターミナルで open-quri のルートに移り、最後の質問の記録を確かめます。

```bash
tail -n 1 apps/demo-api/data/traces.jsonl | uv run --no-project python -c "
import json, sys
t = json.load(sys.stdin)
print('モデル:', t['versions']['model'])
for c in t['tool_calls']:
    print('検索:', c['name'], len(c['results']), '件')
print('引用:', len(t['citations']), '件')
print('トークン:', t['usage'])
"
```

- `モデル:` が `us.amazon.nova-2-lite-v1:0` であること
- `検索:` の行があり、1 件以上返っているものがあること
- `引用:` が `0 件` のときは、回答が教材に基づいているかを、`pnpm dev` のターミナルのトレースで読みます

最後に、`pnpm dev` のターミナルに `vector_search 例外` が出ていないこと。出ていたら、回答は返っていても、埋め込みによる検索が失敗しています。

挨拶（`こんにちは` など）では検索が動きません。検索まで通ったことは、必ず教材の質問で確かめます。

ここまでできれば、open-quri は Bedrock で動いています。

1 問ごとのトークン数と費用は、次のコマンドで出せます（`jq` が必要です。単価は Nova 2 Lite のもので、検索語の埋め込みの費用は含みません）。

```bash
jq -c 'select(.versions.model == "us.amazon.nova-2-lite-v1:0") | {question, "検索": [.tool_calls[] | "\(.name):\(.results|length)"], "入力": .usage.input_tokens, "出力": .usage.output_tokens, "秒": .elapsed_s, "ドル": ((.usage.input_tokens * 0.33 + .usage.output_tokens * 2.75) / 1000000)}' apps/demo-api/data/traces.jsonl
```

Gemini や OpenAI と回答の質を比べるときは、切り替える前と後で**同じ質問**を 5〜10 問送り、検索で返ったチャンクと回答を並べて見ます。モデルも埋め込みも替わるので、1 問だけでは判断できません。

### 10-2. ツールの上限で止まったとき

`pnpm dev` のターミナルに次のエラーが出たときだけ行います。

```text
UsageLimitExceeded: The next tool call(s) would exceed the tool_calls_limit of 6 (tool_calls=7)
```

open-quri は、1 問で使えるツールを 6 回（検索 5 回と、根拠の申告 1 回）までにしています。モデルがそれを超えて呼ぼうとすると、回答の途中で止まります。止まった質問はトレースに残りませんが、それまでの呼び出しには料金がかかります。

> 次の方法は原因を調べるための一時的なもので、**これで回答が返ることは、まだ確かめていません**。上限を上げると、1 問の費用が増えることがあります。Gemini と OpenAI にも効くので、commit しないでください。

**事前の確認**

```bash
grep -n 'tool_calls_limit' packages/chat-core/src/quri_chat_core/infrastructure/agent_factory.py
git status --short packages
```

`tool_calls_limit=6,` と出て、2 つ目は何も出ないこと。

**実行**

```bash
sed -i.bak 's/tool_calls_limit=6,/tool_calls_limit=12,/' packages/chat-core/src/quri_chat_core/infrastructure/agent_factory.py
rm packages/chat-core/src/quri_chat_core/infrastructure/agent_factory.py.bak
```

`pnpm dev` が自動で再起動したら、新しいスレッドで同じ質問を送ります。

**実行後の確認**

```bash
git diff packages
tail -n 1 apps/demo-api/data/traces.jsonl | jq '{question, "検索": [.tool_calls[] | {name, args, "件数": (.results | length)}], usage}'
```

- 1 つ目：`6` が `12` に変わった 1 行だけであること
- 2 つ目：送った質問が出て、何をどの言葉で検索したかが分かること。前の質問が出るなら、まだ止まっています

調べ終わったら、もとの 6 回に戻します。

```bash
git restore packages/chat-core/src/quri_chat_core/infrastructure/agent_factory.py
```

---

## STEP 11：止める・元に戻す

### 11-1. 止める

**事前の確認**：残したい回答があれば、画面から写しておきます。

**実行**：`pnpm dev` のターミナルで **Ctrl+C** を押します。

**実行後の確認**

```bash
curl --noproxy '*' -s -o /dev/null -w '%{http_code}\n' http://localhost:8001/health
```

`000` と出れば、止まっています。Bedrock は呼ばれた分だけの課金なので、AWS 側で消すものはありません。

### 11-2. もとの Gemini・OpenAI に戻す（戻したいときだけ）

STEP 3 までで止めた人は、戻すものはありません。

**事前の確認**

```bash
git status --short
ls apps/demo-api/.env.before-bedrock.local apps/demo-api/data/index-before-bedrock.sqlite
```

- 1 つ目：何も出ないこと。何か出たら、`git stash push -m "bedrock の作業"` で退避します
- 2 つ目：2 つとも出ること。片方しかないときは、ある方だけを戻します（B の人は、もとの索引がありません）

**実行**

```bash
# 索引：Bedrock 用を別の名前で残し、もとの索引を戻す
mv apps/demo-api/data/index.sqlite apps/demo-api/data/index-bedrock.sqlite
mv apps/demo-api/data/index-before-bedrock.sqlite apps/demo-api/data/index.sqlite

# 設定：Bedrock 用を別の名前で残し、もとの設定を戻す
cp apps/demo-api/.env apps/demo-api/.env.bedrock.local
cp apps/demo-api/.env.before-bedrock.local apps/demo-api/.env

# コード：STEP 4 で控えたブランチに戻す（main の例）
git switch main
uv sync --all-packages --all-extras
```

**実行後の確認**

```bash
git branch --show-current
(cd apps/demo-api && uv run --no-sync python scripts/check_settings.py)
```

もとのブランチ名と、もとの提供元（`gemini` か `openai`）が出ること。STEP 4 で変更を退避した人は、`git stash list` で確かめてから `git stash pop` で戻します。

もう一度 Bedrock で動かすときは、`git switch bedrock` と `uv sync --all-packages --all-extras` のあと、索引と設定を逆向きに入れ替えます。

---

## うまくいかないとき

| STEP | 起きること | 原因と対処 |
|---|---|---|
| 1 | `aws --version` が `SyntaxError` になる | 仮想環境に入った別の `aws` が先に見つかっています。`deactivate` を実行します |
| 2・9 | `Error loading SSO Token`、`token has expired` | ログインの期限切れです。`aws sso login --use-device-code` でログインし直します |
| 3・7 | `AccessDeniedException`（`explicit deny in a service control policy`） | 組織のポリシーで止められています。自分では外せないので、アカウントの管理者に相談します |
| 3・7 | `AccessDeniedException`（`being verified`） | 新しいアカウントを AWS が確認中です。時間をおいてやり直します |
| 3・7 | `AccessDeniedException`（上の 2 つ以外） | ロールの権限が足りません。[必要な権限](#必要な権限管理者に渡す情報)を管理者に渡します |
| 4 | `invalid reference: a5110e8` | `git fetch` が済んでいません。STEP 4 の「実行」の 2 を、1 行目からやり直します |
| 6 | ハッシュが一致しない、`patch does not apply` | 貼り付けが欠けているか、`a5110e8` 以外の版にいます。`git rev-parse --short=7 HEAD` を確かめ、6-1 をやり直します |
| 7・9 | 「AWS の認証情報を使えません」 | ログインの期限切れか、`.env` の `AWS_PROFILE` の間違いです |
| 7・9 | `Extra inputs are not permitted` | `.env` に open-quri が知らない項目があります。表示された項目の行を消します。`AWS_PROFILE` が出るなら、STEP 6 のコードが入っていません |
| 8 | `ThrottlingException` で止まる | 呼び出しの上限です。もとの索引は無事ですが、作りかけは使えないので、時間をおいて最初からやり直します。続くときは、Service Quotas で Titan Text Embeddings V2 の上限を見ます |
| 9 | 「埋め込みモデルが一致しません」 | 索引がもとのままです。STEP 8-2 を行います |
| 9 | 「モックモード」で起動する | 表示された理由を直します。理由がないときは、`uv --version` が 0.12.10 以降かを見ます |
| 7・9 | `OPENAI_API_KEY が設定されていません（LLM_PROVIDER=openai）` | 設定がまだ Bedrock に替わっていません。STEP 7 の事前の確認からやり直します |
| 10 | `UsageLimitExceeded`（`tool_calls_limit of 6`） | モデルがツールを呼びすぎています。[10-2](#10-2-ツールの上限で止まったとき) を行います |
| 10 | 回答が「生成できませんでした」になる | 429（呼び出しの上限）のことがあります。1 分待って送り直します |
| 10 | 途中から `internal_error` になる | ログインの期限切れのことがあります。ログインし直し、`pnpm dev` を起動し直します |

## モデルと費用

| 用途 | モデル ID | 100 万トークンあたり（入力 / 出力） | 補足 |
|---|---|---|---|
| 回答（この手順） | `us.amazon.nova-2-lite-v1:0` | $0.33 / $2.75 | 利用申請が要らない |
| 回答（比べる候補） | `global.anthropic.claude-haiku-5-5` | $0.10 / $0.50（※） | 初回だけ、アカウントごとに用途の申請が要る |
| 埋め込み（この手順） | `amazon.titan-embed-text-v2:0` | $0.02 / なし | 日本語は公式には「プレビュー」 |

Nova と Titan は、AWS の料金 API（us-east-1、2026-12-22）の値です。※ は Anthropic の公開価格（入力が 10 万トークンまで）で、Bedrock での価格は AWS の料金ページで確かめてください。

- 講座の索引の作り直しは、約 105 万トークンで約 $0.021 でした（2026-12-22 に、CloudWatch の `InputTokenCount` で計測。確認で送った数件を含みます）
- 回答のモデルを替えるときは、STEP 3 の 1 つ目のコマンドの `--model-id` を替えて呼べることを確かめてから、`.env` の `ANSWER_AGENT_MODEL_NAME` を替えて起動し直します。索引はそのまま使えます

## 必要な権限（管理者に渡す情報）

`us.` で始まるモデル ID は、米国内の複数のリージョンに処理を振り分けます。そのため、推論プロファイルと、振り分け先のモデルの両方に許可が要ります。組織のポリシー（SCP）でリージョンを絞っている場合は、振り分け先のリージョンも許可します。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": [
        "arn:aws:bedrock:us-east-1:<アカウントID>:inference-profile/us.amazon.nova-2-lite-v1:0",
        "arn:aws:bedrock:*::foundation-model/amazon.nova-2-lite-v1:0",
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.titan-embed-text-v2:0"
      ]
    }
  ]
}
```

## 実施した記録（2026-12-22）

講座のリポジトリの手元の環境（WSL2）で、実際の Bedrock を使って行った結果です。

| STEP | 行ったこと | 結果 |
|---|---|---|
| 3 | Nova 2 Lite と Titan V2 を AWS CLI で呼ぶ | どちらも成功 |
| 4・6 | `bedrock` ブランチを作り、差分と依存を入れる | 成功（`boto3` 1.45.6） |
| 7 | 設定を Bedrock に切り替え、open-quri のコードから呼ぶ | 成功。埋め込みは 512 次元、回答は入力 52 / 出力 17 トークンで $0.00006 |
| 8 | 講座の索引を作り直して入れ替える | 成功。9,307 チャンク、約 105 万トークンで約 $0.021 |
| 9 | `pnpm dev` で起動する | 成功 |
| 10 | 画面から `こんにちは` と送る | 成功。検索なし、入力 1,647 / 出力 22 トークン、2.1 秒、約 $0.0006 |
| 10 | 続けて別の質問を送る | **失敗**。7 回目のツール呼び出しで `UsageLimitExceeded` |
| 10-2 | 上限を 12 に上げる | 変更まで。質問の送り直しの結果は、まだない |

金額は、トークン数に料金表の単価を掛けた値で、請求額ではありません。

途中でつまずいた点は 2 つで、どちらも手順に反映しました。

- `apps/demo-api` の中で、ルート用のコマンドを実行して `No such file or directory` になった
- 設定を替える前に STEP 7 の確認をして、`OPENAI_API_KEY が設定されていません` になった

## 確かめたこと

上の記録のほかに、まっさらな複製で次を確かめました。Bedrock の応答は偽物です。

- STEP 4 の 2 から STEP 6 まで：この文書のコマンドで、書いてあるとおりの結果になる
- STEP 6 のテスト：既存の 223 件がすべて通る
- STEP 8 の B：サンプル教材から索引を作れる
- STEP 11-2 のうち、索引を戻すコマンド
- 自動テスト 5 件：質問 → 検索 → 回答の流れが通る。回答のモデルが 429 のときは生成エラーになり、埋め込みが 429 のときは検索なしで回答が返る

まだ確かめていないことは次のとおりです。

- **実際の Bedrock で、教材を検索した回答が返ること**と、その 1 問あたりの費用
- **上限を 12 に上げれば止まらなくなるか**
- **日本語の検索と回答の質**（Gemini・OpenAI との比較）
- **STEP 11 の、設定とブランチを元に戻す操作**
- **macOS での実行**

## 参考

- open-quri: https://github.com/matsuolab/open-quri
- AWS CLI の SSO ログイン: https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html
- pydantic-ai の Bedrock 対応: https://pydantic.dev/docs/ai/models/bedrock/
- Nova 2 Lite: https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-2-lite.html
- Titan Text Embeddings: https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html
- Bedrock の上限: https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html
