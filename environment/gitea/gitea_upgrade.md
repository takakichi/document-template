# Gitea サーバ移行・アップグレード手順書

## 1. 前提条件

| 項目 | 内容 |
|---|---|
| OS | Windows Server → Windows Server |
| Gitea | OSS版 1.25.5 → 1.27.3（指定版） |
| DB | SQLite |
| 配置 | 移行前後で同一（例：C:\gitea） |
| サービス | sc.exe（例：gitea） |
| 用途 | 試行段階のGitリポジトリ管理 |
| 方針 | 事前移行試験なし、旧サーバ保持 |

以下のパス・サービス名・サーバ名は実環境に合わせる。直接更新の可否は1.26、1.27のリリースノートで実施前に確認する。本書では実機検証を行っていない。

## 2. 事前準備

- 新サーバに対応するGit for Windowsを導入し、サービスから利用できるようにする。
- [Gitea 1.27.3](https://dl.gitea.com/gitea/1.27.3/) のWindows用バイナリを取得し、公開チェックサムと照合する。
- 旧サーバで以下を実行し、サービス実行アカウント、起動引数、作業パスを記録する。

```powershell
sc.exe qc gitea
C:\gitea\gitea.exe --version
```

`app.ini` の `[database] PATH`、`[repository] ROOT`、`[server] APP_DATA_PATH`、`ROOT_URL`、各ストレージ設定を確認する。外部保存先、証明書、環境変数、秘密鍵も移行対象とする。SECRET_KEY等は変更しない。

## 3. 旧サーバ停止とバックアップ

利用者に更新停止を通知する。管理者PowerShellで実行する。

```powershell
Stop-Service gitea
Get-Service gitea
Get-Process gitea -ErrorAction SilentlyContinue
```

サービスがStoppedでプロセスが残っていないことを確認する。SQLiteの関連ファイル（WAL等を含む）とリポジトリを同じ停止時点で保全する。

```powershell
robocopy C:\gitea D:\Backup\gitea-1.25.5 /E /COPY:DAT /DCOPY:DAT /R:2 /W:2
$LASTEXITCODE
```

バックアップ先は新規の空フォルダとし、実際の保存先に変更する。終了コード8以上は失敗。0～7でもログとファイル数を確認する。機密情報を含むためアクセスを制限する。

## 4. 新サーバへコピー

旧サーバから実行する。新サーバのコピー先は空にしておく。

```powershell
robocopy C:\gitea \\NEW-SERVER\C$\gitea /E /COPY:DAT /DCOPY:DAT /R:2 /W:2 /LOG:C:\gitea-migration.log
$LASTEXITCODE
```

外部保存先も別途コピーする。/MIRは使用しない。ACLはこのコマンドでは移行しないため、新サーバでサービス実行アカウントに必要な権限を設定する。

## 5. 実行ファイル更新・サービス登録

新サーバで旧実行ファイルを退避し、取得した新版を配置する。

```powershell
Rename-Item C:\gitea\gitea.exe gitea-1.25.5.exe
# ダウンロード済みファイルを配置（パスは実際のものに変更）
Copy-Item C:\Temp\gitea-1.27.3.exe C:\gitea\gitea.exe
C:\gitea\gitea.exe --version
```

`app.ini` のURL、待受ポート、パスを確認する。新規インストールウィザードは実行しない。

管理者コマンドプロンプトで登録する例（既定LocalSystem。実際には旧サービスのアカウントと引数を引き継ぐ）。

```cmd
sc.exe create gitea start= demand binPath= "\"C:\gitea\gitea.exe\" web --work-path \"C:\gitea\" --config \"C:\gitea\custom\conf\app.ini\""
```

旧サービスが別の実行アカウントを使用していた場合はサービス管理画面等で設定する。Git、DB、リポジトリ、ログへのアクセス権とファイアウォールを確認する。

## 6. 起動・確認

```powershell
Start-Service gitea
Get-Service gitea
```

初回起動でDBマイグレーションが実行される。ログを確認し、完了まで待つ。失敗時は安易に再起動やDB編集をしない。

- [ ] Web画面表示・既存ユーザーログイン
- [ ] リポジトリ一覧・履歴・権限確認
- [ ] Clone、Pull、テスト用リポジトリへのPush
- [ ] SSH/LFSを利用していればその確認

必要に応じてサービス停止中に、サービスと同じアカウント・作業パスでHooksを再生成する。

```powershell
cd C:\gitea
.\gitea.exe --work-path C:\gitea --config C:\gitea\custom\conf\app.ini admin regenerate hooks
```

確認後、DNS等の接続先を切り替え、自動起動に設定する。

```cmd
sc.exe config gitea start= auto
```

## 7. 切戻し

新サーバを停止し、接続先を旧サーバに戻し、旧サービスを起動する。新版DBを旧版で開かない。新サーバで更新が発生済みの場合は、差分を保全してから切戻しを判断する。旧サーバの自動起動による二重稼働にも注意する。

## 8. 参考資料

- https://docs.gitea.com/installation/upgrade-from-gitea/
- https://docs.gitea.com/administration/backup-and-restore/
- https://docs.gitea.com/installation/windows-service/
- https://github.com/go-gitea/gitea/releases
