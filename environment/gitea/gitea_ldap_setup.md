# Gitea LDAP（Active Directory）設定手順書

## 1. 前提・方針

Gitea OSS 1.27.3、Windows Server、SQLite、Active Directoryを想定する。サーバ移行完了後に設定する。LDAP via BindDN、LDAPS（636）、初回ログイン時登録を採用し、当面は自動同期を無効とする。既存ローカル管理者を残す。

以下のドメイン、OU、グループは例であり、実環境に合わせる。実機未検証。

## 2. AD側の準備

| 項目 | 例 |
|---|---|
| ドメイン | example.local |
| DC | dc01.example.local |
| 検索用アカウント | svc_gitea |
| 利用許可グループ | GiteaUsers |

検索用アカウントは必要な参照権限のみとし、管理者権限は付与しない。GiteaのWindowsサービス実行アカウントとは別でよい。

RSATのAD PowerShellモジュールがある環境でDNを確認する。

```powershell
Get-ADUser svc_gitea | Select-Object DistinguishedName
Get-ADGroup GiteaUsers | Select-Object DistinguishedName
```

LDAPS用の証明書と信頼チェーンを確認する。社内CAの場合、新サーバのローカルコンピューターの証明書ストアに必要なCA証明書を登録する。

```powershell
Test-NetConnection dc01.example.local -Port 636
```

TCP接続のみの確認である。必要に応じてldp.exeでTLS接続・Bindを確認する。

## 3. Gitea管理画面で設定

サイト管理 → 認証ソース（Authentication Sources）→ 認証ソースの追加。

| 項目 | 設定例 |
|---|---|
| Authentication Type | LDAP (via BindDN) |
| Authentication Name | Active Directory |
| Security Protocol | LDAPS |
| Host | dc01.example.local |
| Port | 636 |
| Skip TLS Verify | 無効 |
| Bind DN | CN=svc_gitea,OU=ServiceAccounts,DC=example,DC=local |
| Bind Password | 検索用アカウントのパスワード |
| User Search Base | DC=example,DC=local |
| User Filter | 下記参照 |
| Admin Filter | 空欄 |
| Username Attribute | sAMAccountName |
| First Name Attribute | givenName |
| Surname Attribute | sn |
| Email Attribute | mail |
| Synchronize Users | 無効 |
| Authentication Source Activated | 有効 |

画面項目名は版・表示言語により異なる場合がある。設定前に停止状態でSQLiteを含むデータ一式をバックアップする。

### 3.1 User Filter（利用グループ制限あり・推奨）

```text
(&(objectCategory=person)(objectClass=user)(sAMAccountName=%s)(memberOf=CN=GiteaUsers,OU=Groups,DC=example,DC=local)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))
```

有効なユーザーかつ指定グループの直接メンバーを対象とする。入れ子グループやプライマリグループはこの例では対象外。

### 3.2 グループ制限なしの場合

```text
(&(objectCategory=person)(objectClass=user)(sAMAccountName=%s)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))
```

検索範囲内の有効ユーザーが対象になるため、利用者制限が必要な場合は採用しない。

## 4. ユーザー・権限管理

初回LDAPログイン時にGiteaユーザーが登録される。ADのmail属性が適切に設定されていることを確認する。既存ローカルユーザーとの名前・メール重複は事前に確認し、自動的に関連付けられると想定しない。

ADは認証・利用者制限、GiteaはOrganization、Team、リポジトリ権限を管理する。管理者権限は当面手動管理とする。

AD無効化やグループ除外だけでは、既存セッション、アクセストークン、SSHキーによるアクセスが直ちに停止するとは限らない。退職・異動時にはGitea側の無効化、権限削除、資格情報失効も実施する。

## 5. 動作確認

- [ ] 許可グループのADユーザーでログイン
- [ ] 初回ユーザー登録、氏名・メール属性確認
- [ ] グループ外・無効アカウントのログイン拒否
- [ ] リポジトリ権限、Clone、Push確認
- [ ] 既存ローカル管理者でログイン

Gitクライアントでは認証方式に応じてパスワード、アクセストークン、SSHキー等を使用する。HTTPSで資格情報を保護する。

## 6. トラブル対応・切戻し

| 事象 | 確認事項 |
|---|---|
| 接続失敗 | DNS、FW、636ポート |
| TLSエラー | DCのFQDN、証明書、CA信頼 |
| Bind失敗 | Bind DN、パスワード、アカウント状態 |
| ユーザー検索失敗 | Search Base、Filter、グループDN |
| 初回登録失敗 | mail属性、既存ユーザーとの重複 |

問題発生時はローカル管理者で認証ソースを無効化する。LDAP設定はSQLiteに保存されるため、移行時はDBとSECRET_KEY等の関連設定を維持する。DB復元が必要な場合は停止後に行い、バックアップ以降の更新消失に注意する。

## 7. 参考資料

- https://docs.gitea.com/administration/authentication/
- https://docs.gitea.com/administration/config-cheat-sheet/
