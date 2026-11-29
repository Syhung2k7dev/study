# opencode-web-search-deep

OpenCode 用のDeep Research検索スキル。反復型のマルチフェーズ検索で、体系的な調査を実現します。

## 概要

このスキルは、以下の5つのフェーズで構成される体系的なウェブ検索プロトコルです：

1. **計画フェーズ** — 検索クエリの設計と調査方針の策定
2. **並列検索フェーズ** — 複数のサブエージェントによる並列検索
3. **中間統合フェーズ** — 収集したデータの構造化とギャップ分析
4. **フィードバックループ** — ギャップを埋めるための反復検索（最低5回、目標10回）
5. **最終統合フェーズ** — 包括的なレポートの作成

OpenCode 側で全工程を完結し、最終レポートまで自動生成されます。

## インストール

### 前提条件

- OpenCode がインストールされていること
- `websearch`、`webfetch`、`task` ツール（OpenCode に標準搭載）
- モデルプロバイダーが `~/.config/opencode/opencode.jsonc` で設定されていること

> **注意:** `websearch` ツールはOpenCodeの標準では無効化されています。Phase 2 の並列
> ワーカーが失敗するため、利用前に `OPENCODE_ENABLE_EXA=true`（または
> `OPENCODE_EXPERIMENTAL=true`）を環境変数に設定し、OpenCode を再起動して
> ください。

### 手順

#### 1. スキルを配置

リポジトリごと置く場合：

```bash
git clone https://github.com/<your-username>/opencode-web-search-deep.git /tmp/opencode-web-search-deep

cp -r /tmp/opencode-web-search-deep ~/.config/opencode/skills/web-search-deep
```

#### 2. サブエージェントをコピー

`web-search-worker` サブエージェントの定義はこのリポジトリに同梱されています。
OpenCode から使えるよう、ユーザー設定配下にコピーしてください：

```bash
cp ~/.config/opencode/skills/web-search-deep/agents/web-search-worker.md ~/.config/opencode/agents/
```

#### 3. モデルを変更する場合（オプション）

このスキルは以下のモデルを使用します：

- **オーケストレーター（計画・統合）**: `opencode-go/kimi-k2.6`（またはデフォルトの高容量モデル）
- **ワーカー（並列検索）**: `opencode-go/deepseek-v4-flash`

別のモデルを使用したい場合は、`web-search-worker.md` の `model` フィールドを
直接編集してください。`opencode models` で実在するプロバイダーIDを確認できます。

`opencode models` で確認できる候補の例：

| 用途 | モデル例 |
|------|---------|
| 高容量 | `opencode-go/kimi-k2.6`, `opencode-go/glm-5.2`, `opencode-go/qwen3.7-max` |
| 高速・低コスト | `opencode-go/deepseek-v4-flash`, `opencode-go/mimo-v2.5`, `opencode-go/qwen3.7-plus` |

## 使い方

OpenCode で以下のように指示します：

```
「〇〇について、deep searchを実施して」
```

OpenCode は自動的に：
1. このスキルをロード
2. 計画フェーズを実行
3. タスクツールで並列ワーカーを起動
4. 中間統合を実行
5. フィードバックループでギャップを埋める
6. 最終レポートを生成

## 必要ツール

このスキルは以下の OpenCode ネイティブツールを使用します（MCP サーバー不要）：

- `websearch` — 検索エンジンのクエリ実行
- `webfetch` — URL コンテンツの取得
- `task` — 並列サブエージェントの実行

これらは OpenCode の組み込みツールなので、追加インストールや有効化は不要です。

## ライセンス

MIT
