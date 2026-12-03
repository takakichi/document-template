# V字型開発 × 生成AI ドキュメントテンプレート

新規開発・改修・不適合対応を共通の工程構成で管理するための**Git登録可能なサンプルリポジトリ**です。
題材は「経営・事業データ分析システム」（売上・コスト、Windows / SQL Server / .NET、日次バッチ）です。

> **重要**: すべての仕様・値・日付・パス・API定義はサンプルです。業務承認済み仕様ではありません。`[要確認]` を残したまま本番適用しないでください。

## フォルダの役割

- `system-docs/`: **稼働中の正式仕様の置き場所**。同梱内容は構成例であり、未承認です。
- `projects/NEW-*`: 新規開発の検討・設計・試験記録
- `projects/CHG-*`: 変更要求、影響分析、差分設計、試験・リリース記録
- `projects/BUG-*`: 不適合の事実・仮説・原因・再現/回帰試験記録
- `ai/`: 人が確認することを前提としたプロンプトとルール
- `src/`, `tests/`: 実装・自動テストの配置先（初期状態は空）

## 使い始める手順

1. `git init` し、必要ならリポジトリを作成してコミットする。
2. `system-docs/` のサンプルを自社の**現行の承認済み仕様**に置き換える。
3. 案件ごとに `projects/_templates/` の適切なひな型を複製し、案件IDを付ける。
4. `01_requirements/` から開始し、設計・実装・試験の順にレビュー承認する。
5. 案件リリース時に `system-docs/` を改訂し、案件ID・反映先の版を記録する。

## 規則

- `system-docs/` は現行仕様の正本。案件フォルダに全文コピーせず、**既存仕様IDと変更前後の差分**を記す。
- `output-list.md` は**提供成果物**（画面・API・ファイル）の一覧。DBやバッチは支える内部仕様として別管理。
- `REQ`, `OUT`, `DB`, `API`, `BAT`, `PQ`, `TC` などのIDを一意に管理する。
- `docs` の工程と`04_tests`でトレーサビリティを維持。AIは判断・承認者ではない。
- `Parquet / DuckDB` は**検証対象・採用未定**。参照系Web/APIの初期データソースはSQL Serverを想定。

詳しくは [`docs-guide.md`](docs-guide.md) と [`system-docs/00_common/index.md`](system-docs/00_common/index.md)。

## Gitへの登録例

```powershell
git init
git add .
git commit -m "Add V-model development document templates"
```

Gitのユーザー名・メールアドレス設定、およびリモート登録は各環境に応じて行ってください。
