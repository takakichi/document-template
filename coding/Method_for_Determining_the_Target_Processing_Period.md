# 処理対象期間の決定方式（改訂版）

## 1. 目的

データ集約処理における処理対象期間の決定を外部化し、運用開始後の実行期間の調整や障害発生時の再実行を容易にする。
また、期間決定ロジックの変更によるデータ集約プログラムの修正および再試験の負担を軽減する。

## 2. 処理方式

処理対象期間の決定とデータ集約処理を分離し、以下の構成とする。

| 構成要素 | 役割 |
|---|---|
| タスクスケジューラ | 指定時刻にプログラムBを起動する。同一タスクについて「新しいインスタンスを開始しない」を設定する。 |
| プログラムB（PowerShell） | 実行日を基準に処理対象期間を算出し、開始日・終了日を引数としてプログラムAを起動する。Aの終了コードをタスクスケジューラへ引き継ぐ。 |
| プログラムA（データ集約処理） | 引数で指定された期間のデータを集約し、DBへの登録・更新を行う。 |

通常実行：`タスクスケジューラ → B → A → DB`

障害時の再実行：`運用担当者 → A（前回と同じ開始日・終了日を明示指定）→ DB`

## 3. 設計方針

### 3.1 責務の分離・保守性

1. プログラムAは処理対象期間の自動計算を行わず、引数で指定された期間のみを処理する。
2. 処理対象期間の算出ロジックはプログラムB（PowerShell）に実装する。
3. 実行期間の変更は原則としてプログラムB側で対応し、プログラムAの修正を不要とする。
4. Bは当初、期間計算、Aの起動、終了コードの引き継ぎに機能を限定する。

### 3.2 引数・処理対象期間

| 引数 | 内容 | 必須 | 形式 |
|---|---|---|---|
| `--from` | 処理開始日 | ○ | `yyyy-MM-dd` |
| `--to` | 処理終了日 | ○ | `yyyy-MM-dd` |

- 開始日および終了日は、いずれも指定日を含む。
- 開始日が終了日より後の場合、または引数の不足・重複・形式不正の場合は引数エラーとする。
- 日時型データの抽出では、**開始日以上、終了日の翌日0時未満**を条件とする。これにより終了日当日の全時刻を対象に含める。
- 終了日の翌日を算出できない日付（例：`9999-12-31`）は引数エラーとする。

SQL抽出条件の例：

```sql
WHERE TargetDate >= @From
  AND TargetDate < @ToExclusive
```

### 3.3 再実行性

- 通常実行はプログラムBからプログラムAを起動する。
- 障害発生時の再実行は、**プログラムAに開始日・終了日を直接指定**して行う。
- 再実行時には、前回の実行ログに記録された開始日・終了日を使用する。Bをそのまま再実行すると基準日が変わるため、同一期間の再実行手段としては使用しない。
- プログラムAは、同一期間を再実行しても重複登録や不整合が生じないよう、更新方式に応じて冪等性を確保する（例：適切なキーによるUPSERT、トランザクションを考慮した対象期間の再作成）。
- 同一期間を指定しても元データが変更されている場合は集約結果が変わり得るため、「同一期間の再処理」と「同一結果の再現」は区別する。

再実行例：

```cmd
ProgramA.exe --from 2026-10-01 --to 2026-11-30
```

### 3.4 ログ記録・終了コード

- プログラムAは**log4net**で処理対象期間、処理結果、異常時の例外・スタックトレース等をファイルに記録する。
- log4netの設定ファイルは、プログラムAの配置ディレクトリを基準に読み込む。出力先・ローテーション等は構成ファイルで管理する。
- ログ初期化に失敗した場合にも、可能な限り標準エラー出力へ異常内容を出力する。
- プログラムBは起動履歴を標準出力・標準エラー出力へ記録する。保存が必要な場合は実行環境側で出力をリダイレクトする。

| 終了コード | 内容 | 返却元 |
|---|---|---|
| `0` | 正常終了 | A |
| `1` | 引数エラー（形式不正・期間不整合など） | A |
| `2` | 業務処理エラー（DB接続エラー・予期せぬ例外・ログ初期化エラーなど） | A |
| `9` | B自身の実行制御エラー（Aの実行ファイル不在など） | B |

BはAが返した`0`・`1`・`2`等の終了コードを原則として変更せずに引き継ぐ。

## 4. 留意事項

1. **期間計算**：基準日からの算出ルールは、データ更新状況や性能を考慮して調整する。`AddMonths`の月末日丸めが業務要件に合うか確認する。
2. **処理期間の上限**：極端に長い期間の誤指定はDB負荷につながる。必要に応じて上限を設けるが、初期段階では過度な制限を設けない。
3. **多重起動**：タスクスケジューラの「新しいインスタンスを開始しない」は同一タスクの重複起動を抑止する。Aの直接起動や別タスク経由の実行までは抑止しないため、運用で重複を避け、必要に応じてAまたはDBで排他制御を検討する。
4. **PowerShellのバージョン**：以下のBサンプルはWindows PowerShell 5.1を基本対象とする。PowerShell 7を利用する場合は、ネイティブコマンドの非ゼロ終了コードが例外扱いされない設定と、終了コードの引き継ぎを確認する。
5. **試験**：引数の正常系・異常系、Aの終了コードの引き継ぎ、ログ設定ファイルの読み込み、同一期間の再実行、タスクスケジューラでの起動を確認する。

## 5. 参考実装

### 5.1 プログラムB（PowerShell）

以下は「実行日の2か月前の同日から実行日まで」を対象とする例であり、期間計算ルールは運用に合わせて変更する。

```powershell
# Windows PowerShell 5.1 を想定
$ErrorActionPreference = "Stop"

try {
    # 基準日を取得
    $today = (Get-Date).Date

    # 2か月前の同日から当日まで（月末はAddMonthsの仕様に従う）
    $from = $today.AddMonths(-2).ToString("yyyy-MM-dd")
    $to   = $today.ToString("yyyy-MM-dd")

    $exePath = "C:\Batch\ProgramA.exe"
    if (-not (Test-Path -LiteralPath $exePath -PathType Leaf)) {
        throw "実行ファイルが見つかりません: $exePath"
    }

    Write-Output "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] 起動開始: $exePath --from $from --to $to"

    & $exePath --from $from --to $to
    $exitCode = $LASTEXITCODE

    Write-Output "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] 起動終了 (終了コード: $exitCode)"
    exit $exitCode
}
catch {
    # Write-Error 自体を停止例外にしないよう標準エラー出力へ直接出力
    [Console]::Error.WriteLine("[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] プログラムBで異常が発生しました: $_")
    exit 9
}
```

※PowerShell 7で実行する場合、`$PSNativeCommandUseErrorActionPreference`が有効な環境ではAの非ゼロ終了コードが例外として扱われることがある。その場合は、A起動前に`$PSNativeCommandUseErrorActionPreference = $false`を設定するなど、終了コードをそのまま受け取る構成にする。

### 5.2 プログラムA（C# / log4net利用）

.NET Framework 4.7系を想定したサンプル。NuGet等で`log4net`を導入し、EXEと同じフォルダに`log4net.config`を配置する。設定は以下の起動時コードで読み込むため、`AssemblyInfo.cs`側での重複初期化は行わない。

```csharp
using System;
using System.Globalization;
using System.IO;
using System.Reflection;
using log4net;
using log4net.Config;

class Program
{
    private static readonly ILog Logger =
        LogManager.GetLogger(typeof(Program));

    static int Main(string[] args)
    {
        bool loggerReady = false;

        try
        {
            // EXE配置フォルダを基準にlog4net設定を読み込む
            string configPath = Path.Combine(
                AppDomain.CurrentDomain.BaseDirectory,
                "log4net.config");

            if (!File.Exists(configPath))
                throw new FileNotFoundException(
                    "log4net設定ファイルが見つかりません。", configPath);

            var repository = LogManager.GetRepository(
                Assembly.GetEntryAssembly());
            XmlConfigurator.Configure(repository, new FileInfo(configPath));
            loggerReady = true;

            DateTime from;
            DateTime to;

            if (!TryGetPeriod(args, out from, out to))
            {
                Logger.Error(
                    "引数不正。使用方法: ProgramA.exe --from yyyy-MM-dd --to yyyy-MM-dd");
                return 1;
            }

            Logger.Info($"処理開始 - 対象期間: {from:yyyy-MM-dd} ～ {to:yyyy-MM-dd}");
            ExecuteAggregation(from, to);
            Logger.Info("正常終了");
            return 0;
        }
        catch (Exception ex)
        {
            // ログ設定が失敗していても異常を確認できるようにする
            try
            {
                if (loggerReady)
                    Logger.Error("異常終了", ex);
            }
            catch
            {
                // ロガー自体の障害でも標準エラー出力を試みる
            }

            Console.Error.WriteLine(ex.ToString());
            return 2;
        }
        finally
        {
            try
            {
                LogManager.Shutdown();
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine("ログ終了処理エラー: " + ex);
            }
        }
    }

    static bool TryGetPeriod(
        string[] args, out DateTime from, out DateTime to)
    {
        from = DateTime.MinValue;
        to = DateTime.MinValue;

        if (args == null || args.Length != 4)
            return false;

        string fromText = null;
        string toText = null;

        for (int i = 0; i < args.Length; i += 2)
        {
            switch (args[i])
            {
                case "--from":
                    if (fromText != null) return false;
                    fromText = args[i + 1];
                    break;
                case "--to":
                    if (toText != null) return false;
                    toText = args[i + 1];
                    break;
                default:
                    return false;
            }
        }

        if (fromText == null || toText == null)
            return false;

        if (!DateTime.TryParseExact(
                fromText, "yyyy-MM-dd", CultureInfo.InvariantCulture,
                DateTimeStyles.None, out from))
            return false;

        if (!DateTime.TryParseExact(
                toText, "yyyy-MM-dd", CultureInfo.InvariantCulture,
                DateTimeStyles.None, out to))
            return false;

        // 終了日の翌日を計算するため、最大日付は許可しない
        return from <= to && to < DateTime.MaxValue.Date;
    }

    static void ExecuteAggregation(DateTime from, DateTime to)
    {
        // 終了日当日の全時刻を含むため、翌日0時未満を上限とする
        DateTime toExclusive = to.AddDays(1);

        // 既存のデータ集約・DB登録更新処理を呼び出す
        // 例: WHERE TargetDate >= @From AND TargetDate < @ToExclusive
    }
}
```

> **補足**：上記は引数処理・起動制御の参考実装であり、DB集約・登録更新処理およびlog4netの具体的な出力設定は対象システムに合わせて実装する。実際の運用前に結合試験を実施する。
