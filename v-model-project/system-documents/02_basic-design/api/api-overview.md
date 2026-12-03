# API外部仕様（概要）

- ID: API-001
- 状態: 候補・未承認

## 提供範囲

読み取り専用JSON API。Web/APIに同一の認証・認可ルールを適用する。

| アウトプット | メソッド・パス（仮） | 主な検索条件 |
|---|---|---|
| OUT-005 | GET /api/v1/departments/summary | fiscalYear, departmentId |
| OUT-006 | GET /api/v1/projects/summary | fiscalYear, projectId |

## 共通ルール（要確認）

- 呼出者と利用目的に対応した認証方式を決める。
- 認可できないデータは返却しない（フィルタと禁止の使い分けは要設計）。
- APIアクセス日時、呼出者、URL、結果、ステータス、所要時間、リクエストIDを記録。秘密情報は記録しない。
- ページング、日付書式、金額桁数、エラー形式は要確認。

機械可読な契約の例は [`openapi.yaml`](openapi.yaml) を参照。**仮の定義であり、実装に使用する前に確定が必要**。
