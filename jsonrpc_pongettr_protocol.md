# JSON-RPC pongettr protocol 仕様書

本ドキュメントは、pongettrアーキテクチャにおける各モジュール（Operator）が準拠すべき通信プロトコルの絶対ルールを定義する。
LLMエージェントが新しいOperatorのコードを生成する際は、必ずこの仕様に完全準拠すること。

## 1. 基本仕様
- 通信の土台は **JSON-RPC 2.0** を使用する。
- HTTPのPOSTメソッド、または標準入出力（stdio）等、トランスポート層は問わない。
- 1つのOperatorは、`put`、`get`、`help` の **最大3つのメソッド (`method`) のみ** を実装すること。独自メソッドは原則禁止する（将来的なMCP等の標準規格とのDual Stack化の際に衝突を防ぐため）。
- **実装の必須・任意（Method not found の許容）:**
  - `help` メソッドは**全Operatorで実装必須**とする。
  - `put` と `get` は、Operatorの役割（純粋関数型なら `put` のみ、フェッチャー型なら `get` のみ等）に応じて必要な方のみを実装すればよい。
  - 未実装のメソッドが呼ばれた場合は、JSON-RPC標準エラーの **`-32601 (Method not found)`** を返すこと。無駄なダミー関数は実装しなくてよい。

## 2. メソッド定義

### ① `put`（任意実装）
- **役割:** データの保存、処理の実行依頼、状態の変更（副作用のある操作）。データの変換のみを行う純粋関数型Operatorの主役。
- **`params`:** Operatorごとに任意のJSONオブジェクトを定義してよい。
- **戻り値:** 処理結果を後述の `{ meta, value }` フォーマットで返す。

### ② `get`（任意実装）
- **役割:** データの取得、検索、状態の確認（副作用のない操作）。データストア型やフェッチャー型Operatorの主役。
- **`params`:** 検索クエリや取得件数（limit等）など、Operatorごとに任意のJSONオブジェクトを定義してよい。
- **戻り値:** 取得したデータを後述の `{ meta, value }` フォーマットで返す。

### ③ `help`（必須実装）
- **役割:** このOperatorの仕様（自己紹介、メソッドの引数、注意事項）を返す。
- **`params`:** なし。
- **戻り値:** 同一ディレクトリにある `help_text.md` の中身（Markdownテキスト）を読み込み、そのまま文字列として `value` に入れて返す。
- **備考:** 返却される Markdown テキストは**「人間（未来の自分）が読んで理解できること」を大前提とするが、同時に「他のLLMエージェントがツール定義として解釈しやすい構造（箇条書きでの引数指定など）」になっているとなお良い。**

## 3. 戻り値（Response）の共通データ構造
`result` の中身は、必ず `meta` と `value` の2つのキーを持つオブジェクトにすること。
このルールは、単一の戻り値だけでなく、履歴として追記（Append）される各処理結果のオブジェクトにおいても同様に適用される。

### 3.1. `meta` オブジェクトの最低限の仕様（Spec）
後続のOperatorやオーケストレーターOperatorが履歴を機械的に処理（フィルタリングやソート）できるように、`meta` には以下のキーを**必須**で含めること。

- **`operator` (string, 必須):**
  処理を行ったモジュールの名前（例: `"mail-store-operator"`, `"summary-operator"`）。誰が追記したデータなのかを証明する署名となる。
- **`created_at` (string, 必須):**
  処理が完了した日時。必ず **ISO8601形式**（例: `"2026-02-21T10:00:00Z"`）とすること。イベントソーシングにおいて、時系列順に並び替えるための絶対の基準となる。
- **`status` (string, 必須):**
  処理の成否や状態。原則として `"ok"`, `"failed"`, `"skipped"`、およびストリーミング中の `"streaming"` のいずれかを入れる。エラーで処理が完了しなかった場合でも例外（Exception）でシステムを落とさず、`status: "failed"` として記録を残すこと。
- **`version` (string, 必須):**
  「v2-shorts-killer」や「gpt-4o」など、どのロジックやLLMモデルで処理されたかが人間（およびデバッグ時のLLM）にわかる目印。厳密なセマンティックバージョニングは不要。

#### 任意の追加項目（推奨）
- **`error` (string, 任意):**
  `status: "failed"` の場合、簡単なエラー理由（例: `"ollama timeout"`）を記載する。

### 3.2. 構造イメージ
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "meta": {
      "operator": "youtube-operator",
      "status": "ok",
      "created_at": "2026-02-21T10:00:00Z",
      "version": "v1-base"
    },
    "value": {
      // 任意の処理結果、またはAppendされた配列
    }
  }
}
```

### 3.3.【参考】チェイン（追記）されたデータの表現例
オーケストレーター（配線係）やデータストアから `get` した場合、`value` の中身は「オリジナルデータ」と「各Operatorが追記（Append）した履歴」が連なった形になる。

以下は、メールを分類し、要約（1回タイムアウトで失敗し、再実行で成功）したデータがストアから返却される際の、理想的なレスポンス例である。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "meta": {
      "operator": "mail-store-operator",
      "status": "ok",
      "version": "v1-base",
      "created_at": "2026-02-21T10:05:00Z"
    },
    "value": {
      "_id": "msg_001",
      "original": {
        "subject": "週末特別セール！全品30%OFF",
        "body": "..."
      },
      "results": [
        {
          "meta": { 
            "operator": "classify-operator", 
            "version": "0.1.0", 
            "status": "ok", 
            "created_at": "2026-02-21T10:00:02Z" 
          },
          "value": { "type": "sale", "spam_score": 0.1 }
        },
        {
          "meta": { 
            "operator": "summary-operator", 
            "version": "ollama-llama3-01", 
            "status": "failed", 
            "error": "ollama timeout", 
            "created_at": "2026-02-21T10:00:15Z" 
          },
          "value": null
        },
        {
          "meta": { 
            "operator": "summary-operator", 
            "version": "retry-gemma2-01", 
            "status": "ok", 
            "created_at": "2026-02-21T10:01:00Z" 
          },
          "value": { "summary": "週末に全品30%オフのセールが開催されます。" }
        }
      ]
    }
  }
}
```

## 4. ストリーミング（Streaming）対応
LLMによるテキスト生成や、長大な検索結果の順次返却など、ストリーミングが必要な場合は **NDJSON (Newline Delimited JSON)** 形式を採用する。WebSocketやSSE等の重いプロトコルは使用しない。

- HTTPのチャンク転送（`Transfer-Encoding: chunked`）等を利用し、改行区切りで1行ごとに完全な JSON-RPC レスポンス（`{meta, value}` 形式）を送信する。
- 継続中のチャンクは `meta.status: "streaming"` とする。
- 完了時（最終チャンク）は `meta.status: "ok"` を返し、ストリームを閉じる。

**ストリーミングレスポンスの出力例（各行が1つのJSONオブジェクト）:**
```json
{"jsonrpc": "2.0", "id": 1, "result": {"meta": {"operator": "llm-operator", "status": "streaming", "version": "v1", "created_at": "2026-02-22T10:00:01Z"}, "value": {"chunk": "こん"}}}
{"jsonrpc": "2.0", "id": 1, "result": {"meta": {"operator": "llm-operator", "status": "streaming", "version": "v1", "created_at": "2026-02-22T10:00:02Z"}, "value": {"chunk": "にち"}}}
{"jsonrpc": "2.0", "id": 1, "result": {"meta": {"operator": "llm-operator", "status": "streaming", "version": "v1", "created_at": "2026-02-22T10:00:03Z"}, "value": {"chunk": "は"}}}
{"jsonrpc": "2.0", "id": 1, "result": {"meta": {"operator": "llm-operator", "status": "ok", "version": "v1", "created_at": "2026-02-22T10:00:03Z"}, "value": {"done": true}}}
```

## 5. エラーハンドリング
- 厳密すぎるエラー定義は不要。
- JSON-RPC 2.0 の標準エラーフォーマット（`error: { code, message }`）を使用して返すこと。
- 未実装メソッドが呼ばれた場合は `-32601 (Method not found)` を返す。
- エラーが発生してもシステム全体をパニックさせず、呼び出し側（Userや他のOperator）が無視できるような設計を心がけること。
