# Chart.jsによる実績値・予測値の折れ線グラフ描画

## 1. 目的

月別の実績値と予測値を連続した折れ線グラフで表示し、線の色、線種、点の形状によって区別する。売上高、受注高、原価、利益などに共通利用できる構成とする。

## 2. 前提条件

- Chart.js 4.x（UMD版）を使用する。
- イントラネット上のWebサーバ（IIS等）にJavaScriptを配置し、CDNは使用しない。
- WebAPIはJSON形式でデータを返す。同一オリジンのAPIを想定する。
- X軸は年月のカテゴリ軸とし、データは年月の昇順、1か月につき1件とする。
- 実績期間の後に予測期間が続くことを基本とする。
- ブラウザはFetch APIに対応したものを使用する。

## 3. 表示仕様

| 項目 | 実績値 | 予測値 |
|---|---|---|
| 線の色 | 青（#3478d4） | オレンジ（#e08b31） |
| 線種 | 実線 | 破線 |
| 点の形状 | 丸（circle） | 三角（triangle） |
| 点の半径 | 4 | 5 |
| ツールチップ | 実績値：数値 | 予測値：数値 |

最後の実績値から最初の予測値への線分は予測値のスタイルとする。点は各点自身の区分で判定する。色だけでなく線種と形状も変えることで白黒印刷時にも区別できる。

## 4. Chart.jsの配置

公式サイトまたは公式GitHubのリリースから採用する4.xのバージョンを決定し、npmパッケージ等に含まれる `dist/chart.umd.js` または `dist/chart.umd.min.js`（配布版により異なる）を取得する。必要に応じてインターネット接続可能な端末で取得し、社内の持込手順に従う。

- 公式サイト：https://www.chartjs.org/
- リリース：https://github.com/chartjs/Chart.js/releases
- npm：https://www.npmjs.com/package/chart.js

配置例（Webアプリケーションのルートを基準とする）：

```text
WebApp/
├── forecast.html
├── scripts/
│   ├── lib/
│   │   └── chartjs/
│   │       ├── chart.umd.js
│   │       └── LICENSE.md
│   └── actual-forecast-chart.js
└── api/ （WebAPIのURL例。物理フォルダである必要はない）
```

採用バージョンを記録し、ライセンス（MIT）の原文を保管する。以下では配置ファイル名を `chart.umd.js` とする。取得したファイル名が異なる場合はHTMLの参照先も変更する。IISで静的コンテンツが有効であり、JavaScriptがHTTP 200で取得できることを確認する。

## 5. WebAPI仕様例

### 5.1 レスポンス

GET `./api/sales`（仮のURL）

Content-Type: `application/json`

```json
[
  { "month": "2026-07", "value": 65, "isForecast": false },
  { "month": "2026-08", "value": 75, "isForecast": false },
  { "month": "2026-09", "value": 80, "isForecast": true },
  { "month": "2026-10", "value": 86, "isForecast": true },
  { "month": "2026-11", "value": 82, "isForecast": true },
  { "month": "2026-12", "value": 100, "isForecast": true }
]
```

### 5.2 JSON項目定義

| 項目名 | 型 | 必須 | 内容 |
|---|---|---|---|
| month | string | ○ | 年月（YYYY-MM） |
| value | number / null | ○ | 集計値。欠損はnull、ゼロは0 |
| isForecast | boolean | ○ | false：実績値、true：予測値 |

空データは `[]` とする。年月の重複は不可。欠損月を軸に残す場合は、該当月のvalueをnullとして返す。予測開始月を画面側に固定せず、API側で区分を決定する。数値の単位はAPIと画面で事前に取り決める。

## 6. 共通描画関数

`scripts/actual-forecast-chart.js`

```javascript
function createActualForecastChart(canvas, sourceData, options = {}) {
    const { label = '集計値', unit = '' } = options;
    const actualColor = '#3478d4';
    const forecastColor = '#e08b31';

    if (!Array.isArray(sourceData)) {
        throw new Error('レスポンスは配列である必要があります。');
    }

    const rows = sourceData.map(item => {
        if (!item || typeof item.month !== 'string' ||
            !/^\d{4}-(0[1-9]|1[0-2])$/.test(item.month) ||
            !(item.value === null || Number.isFinite(item.value)) ||
            typeof item.isForecast !== 'boolean') {
            throw new Error('データ形式が不正です。');
        }
        return { ...item };
    }).sort((a, b) => a.month.localeCompare(b.month));

    if (new Set(rows.map(item => item.month)).size !== rows.length) {
        throw new Error('年月が重複しています。');
    }

    const isForecast = index => rows[index]?.isForecast === true;
    const color = index => isForecast(index) ? forecastColor : actualColor;

    return new Chart(canvas, {
        type: 'line',
        data: {
            labels: rows.map(item => item.month),
            datasets: [{
                label,
                data: rows.map(item => item.value),
                borderColor: actualColor,
                borderWidth: 2,
                tension: 0,
                fill: false,
                spanGaps: false,
                segment: {
                    borderColor: ctx => color(ctx.p1DataIndex),
                    borderDash: ctx => isForecast(ctx.p1DataIndex)
                        ? [6, 4] : []
                },
                pointStyle: ctx => isForecast(ctx.dataIndex)
                    ? 'triangle' : 'circle',
                pointBackgroundColor: ctx => color(ctx.dataIndex),
                pointBorderColor: ctx => color(ctx.dataIndex),
                pointRadius: ctx => isForecast(ctx.dataIndex) ? 5 : 4,
                pointHoverRadius: 7
            }]
        },
        options: {
            responsive: true,
            scales: {
                x: { type: 'category', title: { display: true, text: '年月' } },
                y: { title: { display: Boolean(unit), text: unit } }
            },
            plugins: {
                title: { display: true, text: label },
                legend: { display: false },
                tooltip: {
                    callbacks: {
                        label: ctx => {
                            const type = isForecast(ctx.dataIndex)
                                ? '予測値' : '実績値';
                            return `${type}: ${ctx.formattedValue}${unit ? ' ' + unit : ''}`;
                        }
                    }
                }
            }
        }
    });
}
```

線分の終点（`p1DataIndex`）を判定することで、実績最終月から予測開始月への線も破線となる。点の形状は `dataIndex` で判定する。カテゴリ軸を使用するため日付アダプタは不要である。ただし、欠損月をAPIが省略すると月間隔は均等なカテゴリ間隔となる。

## 7. HTMLおよびWebAPI呼び出し例

`forecast.html`

```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>月別売上高</title>
    <style>
        .chart-container { max-width: 900px; margin: auto; }
        .legend { display: flex; gap: 24px; justify-content: center; }
        .legend-item { display: inline-flex; align-items: center; gap: 6px; }
    </style>
</head>
<body>
    <div class="chart-container">
        <div class="legend">
            <span class="legend-item">
                <svg width="40" height="16" aria-hidden="true">
                    <path d="M0 8 H40" stroke="#3478d4" stroke-width="2"/>
                    <circle cx="20" cy="8" r="4" fill="#3478d4"/>
                </svg>実績値
            </span>
            <span class="legend-item">
                <svg width="40" height="16" aria-hidden="true">
                    <path d="M0 8 H40" stroke="#e08b31" stroke-width="2"
                          stroke-dasharray="6 4"/>
                    <path d="M20 3 L25 12 H15 Z" fill="#e08b31"/>
                </svg>予測値
            </span>
        </div>
        <p id="status" role="status"></p>
        <canvas id="myChart" role="img" aria-label="月別売上高の実績値と予測値"></canvas>
    </div>

    <script src="./scripts/lib/chartjs/chart.umd.js"></script>
    <script src="./scripts/actual-forecast-chart.js"></script>
    <script>
        let chart = null;

        async function loadChart() {
            const status = document.getElementById('status');
            status.textContent = '読み込み中...';
            try {
                const response = await fetch('./api/sales', {
                    credentials: 'same-origin',
                    headers: { Accept: 'application/json' }
                });
                if (!response.ok) {
                    throw new Error(`HTTP ${response.status}`);
                }
                const sourceData = await response.json();
                if (chart) {
                    chart.destroy();
                    chart = null;
                }
                chart = createActualForecastChart(
                    document.getElementById('myChart'),
                    sourceData,
                    { label: '月別売上高', unit: '万円' }
                );
                status.textContent = sourceData.length === 0 ||
                    sourceData.every(item => item.value === null)
                    ? '表示対象データがありません。' : '';
            } catch (error) {
                if (chart) {
                    chart.destroy();
                    chart = null;
                }
                status.textContent = 'グラフの表示に失敗しました。';
                console.error(error);
            }
        }
        loadChart();
    </script>
</body>
</html>
```

標準凡例はデータセット単位のため、今回はHTML/SVGによる固定凡例を採用する。凡例は表示専用であり、クリックによる表示切替は実装しない。表示色を変更する場合は共通関数と凡例を合わせて変更する。

Windows統合認証のAPIを同一オリジンで利用する場合、ブラウザの統合認証設定やIISの認証設定が適切であることを確認する。別オリジンの場合のCORSや認証設定は本資料の対象外とする。厳格なCSPを使用する場合はインラインスクリプト・スタイルを外部ファイルに分離する。

## 8. 点の形状

| pointStyle | 形状 |
|---|---|
| circle | 丸 |
| triangle | 三角 |
| rect | 四角 |
| rectRounded | 角丸四角 |
| rectRot | ひし形 |
| cross | 十字 |
| crossRot | バツ |
| star | 星状 |
| line | 線 |
| dash | 短い線 |

## 9. 方式比較

| 項目 | 予測開始月を画面で指定 | APIで区分を指定 |
|---|---|---|
| 実装 | 簡単 | 若干追加が必要 |
| 年度またぎ | 年月比較等が必要 | 対応可能 |
| 集計対象別の予測開始時期 | 個別設定が必要 | データで管理可能 |
| 共通化 | 条件付き | 容易 |

本資料ではAPIで区分を指定する方式を採用する。実績値と予測値を同じ月に並べて比較する場合は、別データセット方式を検討する。

## 10. 動作確認項目

| No. | 確認内容 | 期待結果 |
|---|---|---|
| 1 | 実績値のみ | 青色の実線・丸 |
| 2 | 予測値のみ | オレンジ色の破線・三角 |
| 3 | 実績値から予測値へ切替 | 境界の線分から破線 |
| 4 | 年度またぎ | 年月順で正しく表示 |
| 5 | ツールチップ | 区分・値・単位が正しい |
| 6 | nullと0 | nullは欠損、0は数値として表示 |
| 7 | 空配列・全件null | データなしメッセージ |
| 8 | HTTPエラー・不正JSON・不正項目 | エラーメッセージ |
| 9 | 年月重複 | エラーメッセージ |
| 10 | 再描画 | 既存グラフを破棄して再描画 |
| 11 | 外部通信を遮断 | グラフが正常に表示される |
| 12 | 白黒印刷 | 線種・点の形状で区別可能 |

## 11. 参考資料

- [Chart.js Line Chart / Segment](https://www.chartjs.org/docs/latest/charts/line.html#segment)
- [Line Segment Styling](https://www.chartjs.org/docs/latest/samples/line/segments.html)
- [Point Styling](https://www.chartjs.org/docs/latest/samples/line/point-styling.html)
- [Integration](https://www.chartjs.org/docs/latest/getting-started/integration.html)

## 12. 留意事項

本資料はChart.js 4.xを想定した実装案であり、実ブラウザ・IIS・実WebAPIでの動作確認は未実施である。APIのURL、集計値の単位、採用するChart.jsの具体的なバージョンは実環境に合わせて決定する。複数系列の同時表示、予測区間の背景色変更、凡例による系列切替は今回の対象外とする。
