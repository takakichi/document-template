# Gitea SMTP設定手順書

## 1. 前提・方針

Gitea 1.27.3、Windowsサービス、社内SMTPサーバを想定する。
サーバ移行完了後に実施する。
SMTPホスト、ポート、認証方式、送信元、リレー許可条件はメール管理者に確認する。

## 2. 設定ファイル

`C:\gitea\custom\conf\app.ini` をバックアップして編集する。既存セクションに追記し、重複させない。

### 2.1 SMTP認証なし（社内リレー、ポート25）

```ini
[mailer]
ENABLED = true
PROTOCOL = smtp
SMTP_ADDR = smtp.example.local
SMTP_PORT = 25
FROM = gitea@example.co.jp
```

平文通信の例。社内規定で許可される場合に限る。接続元IPによるリレー制限がある場合、新サーバを許可対象に追加する。

### 2.2 SMTP認証あり（STARTTLS、ポート587）

```ini
[mailer]
ENABLED = true
PROTOCOL = smtp+starttls
SMTP_ADDR = smtp.example.local
SMTP_PORT = 587
FROM = gitea@example.co.jp
USER = gitea@example.co.jp
PASSWD = `your-password`
```

ポート465の暗黙TLSを使用する場合は `PROTOCOL = smtps`、`SMTP_PORT = 465` とする。TLS検証は無効化しない。社内CAの場合は信頼済み証明書を適切に登録する。パスワードを含む設定ファイル・バックアップのアクセス権を制限し、Gitに登録しない。

### 2.3 通知設定

```ini
[service]
ENABLE_NOTIFY_MAIL = true
```

メール通知が必要な場合に有効化する。ユーザー側の通知設定や購読状態にも依存する。

## 3. 接続確認と反映

```powershell
Test-NetConnection smtp.example.local -Port 25
# STARTTLSの場合は587、SMTPSの場合は465に変更
Restart-Service gitea
Get-Service gitea
```

TCP接続成功はSMTP認証やTLS成功を保証しない。

管理者でログインし、サイト管理 → 設定（Configuration）→ メーラー設定からテストメールを送信する。画面名は表示言語・版により異なる場合がある。

## 4. 動作確認

- [ ] SMTP接続成功
- [ ] Gitea起動・ログにエラーなし
- [ ] テストメール送信・受信
- [ ] 送信元アドレスが正しい
- [ ] 必要に応じ通知メール受信

## 5. トラブル対応

| 事象 | 確認事項 |
|---|---|
| 接続不可 | DNS、FW、ポート |
| リレー拒否 | 新サーバIP、送信元許可 |
| 認証失敗 | USER、PASSWD、SMTP認証方式 |
| TLSエラー | ホスト名、証明書、有効期限、CA |
| 受信不可 | Giteaログ、SMTPログ、迷惑メール判定 |

切戻しはバックアップしたapp.iniを復元し、サービスを再起動する。

## 6. 参考資料

- https://docs.gitea.com/administration/email-setup/
- https://docs.gitea.com/administration/config-cheat-sheet/
