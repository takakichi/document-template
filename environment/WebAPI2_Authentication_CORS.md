# ASP.NET Web API 2 Windows認証・匿名認証共存方式 検討資料

## 1. 目的

同一のXML Web APIサービス内でURL単位にWindows認証と匿名認証を切り替え、開発・保守・リリースの負担を軽減する。

## 2. 前提条件

| 項目 | 内容 |
|---|---|
| 開発環境 | Visual Studio 2022 / C# |
| フレームワーク | .NET Framework 4.7系 / ASP.NET Web API 2 |
| サーバー | Windows Server 2022 / IIS 10 |
| 利用環境 | 社内イントラネット |
| HTTPメソッド | GETを基本とする |
| レスポンス | XML |
| Windows認証利用元 | Windowsアプリ・バッチ処理 |
| 匿名API利用元 | Tomcatの画面上のJavaScript |
| Apache・Tomcat | サーバー設定変更なし |
| JavaScript | 外部ライブラリ不要 |

## 3. 方式比較と採用方針

| 項目 | サービス分離 | 同一サービス内URL分離 |
|---|---|---|
| 開発プロジェクト | 複数になり得る | 1つ |
| IISアプリケーション | 2つ | 1つ |
| アプリケーションプール | 分離可能 | 共通 |
| 認証設定 | アプリ単位 | URL単位 |
| 業務処理 | 共通DLL等で共有 | Serviceクラスで共有 |
| リリース | 複数配置 | 1回 |
| 障害影響 | 分離可能 | 共通 |
| 方針 | 代替案 | 第一候補 |

Windows認証を既定とし、明示的に許可したAPIのみ匿名アクセスを認める。IISとWeb APIの両方で制御する。正式採用はPoC成功を条件とする。Apacheのリバースプロキシ変更は制約により対象外とする。

## 4. システム構成

```mermaid
flowchart TD
    T[Apache / Tomcat] -->|画面配信| B[利用者ブラウザ JavaScript]
    B -->|匿名 GET / CORS| P
    C[Windowsアプリ・バッチ] -->|Windows認証| I
    subgraph IIS[IIS / Web API 2 単一アプリ]
      P[PublicController / api/public]
      I[InternalController / api/internal]
      P --> S[共通Service・XML生成]
      I --> S
    end
    S --> D[(SQL Server)]
```

## 5. URL設計

| URL（アプリ相対） | メソッド | 認証 |
|---|---|---|
| /api/public/status | GET | 匿名 |
| /api/public/products | GET | 匿名 |
| /api/internal/products | GET | Windows |
| /api/internal/user | GET | Windows |
| その他 | — | 原則Windows |

同じ業務処理でも入口を分ける。匿名APIに返却してよい項目は個別に審査する。

## 6. IIS設定

### 6.1 役割サービス

管理者PowerShellで確認し、未導入の場合のみインストールする。

```powershell
Get-WindowsFeature Web-Windows-Auth
Install-WindowsFeature Web-Windows-Auth
```

アプリケーションプールは CLR v4.0、統合パイプライン、標準では ApplicationPoolIdentity とする。

### 6.2 認証設定

| 項目 | アプリ全体 | api/public配下 |
|---|---|---|
| 匿名認証 | 無効 | 有効 |
| Windows認証 | 有効 | 無効 |
| 基本認証 | 無効 | 無効 |
| ASP.NET偽装 | 無効 | 無効 |

### 6.3 AppCmdによる設定（第一候補）

共用IISの認証セクションをサーバー全体でロック解除せず、ApplicationHost.configで管理する。以下は管理者CMDで実行する例。サイト名・アプリ名は実環境に合わせる。

```cmd
cd /d %windir%\system32\inetsrv
appcmd add backup BeforeXmlWebApiAuth
appcmd set config "Default Web Site/XmlWebApi" /section:system.webServer/security/authentication/anonymousAuthentication /enabled:false /commit:apphost
appcmd set config "Default Web Site/XmlWebApi" /section:system.webServer/security/authentication/windowsAuthentication /enabled:true /commit:apphost
appcmd set config "Default Web Site/XmlWebApi/api/public" /section:system.webServer/security/authentication/anonymousAuthentication /enabled:true /commit:apphost
appcmd set config "Default Web Site/XmlWebApi/api/public" /section:system.webServer/security/authentication/windowsAuthentication /enabled:false /commit:apphost
```

基本認証はIISで無効を確認する。物理フォルダのないルーティングURLへの設定適用は未検証のためPoCで確認する。設定変更前後の有効構成と実際のHTTP応答を確認する。IISバックアップの復元は他アプリにも影響し得るため管理者と調整する。

## 7. Web.config

AppCmd方式の場合はASP.NET側の設定を既存Web.configに統合する。

```xml
<configuration>
  <system.web>
    <compilation targetFramework="4.7" />
    <httpRuntime targetFramework="4.7" />
    <authentication mode="Windows" />
    <identity impersonate="false" />
    <authorization>
      <deny users="?" />
    </authorization>
  </system.web>
  <location path="api/public">
    <system.web>
      <authorization>
        <allow users="*" />
      </authorization>
    </system.web>
  </location>
</configuration>
```

既存のhandlers、assemblyBinding、接続文字列等は維持する。実際の対象Frameworkが4.7.2等の場合は合わせる。

### 7.1 代替：Web.configでIIS認証も管理

認証セクションの委任が許可されている場合のみ、以下をconfiguration直下に追加し、既存のlocationと統合する。AppCmd方式と二重管理しない。

```xml
<system.webServer>
  <security>
    <authentication>
      <anonymousAuthentication enabled="false" />
      <windowsAuthentication enabled="true" />
    </authentication>
  </security>
</system.webServer>
<location path="api/public">
  <system.webServer>
    <security>
      <authentication>
        <anonymousAuthentication enabled="true" />
        <windowsAuthentication enabled="false" />
      </authentication>
    </security>
  </system.webServer>
</location>
```

## 8. プロジェクト構成

```text
XmlWebApi/
├── App_Start/WebApiConfig.cs
├── Controllers/PublicController.cs
├── Controllers/InternalController.cs
├── Models/Product.cs
├── Services/ProductService.cs
├── Global.asax
├── Global.asax.cs
└── Web.config
```

## 9. C#サンプル

Visual StudioのASP.NET Web API 2プロジェクトを使用する。NuGetの既存Web API関連パッケージとバージョンを合わせる。

```powershell
Install-Package Microsoft.AspNet.WebApi.Cors
```

### WebApiConfig.cs

```csharp
using System.Web.Http;
namespace XmlWebApi
{
    public static class WebApiConfig
    {
        public static void Register(HttpConfiguration config)
        {
            config.EnableCors();
            config.MapHttpAttributeRoutes();
            config.Filters.Add(new AuthorizeAttribute());
            config.Formatters.Remove(config.Formatters.JsonFormatter);
            config.Formatters.XmlFormatter.UseXmlSerializer = true;
        }
    }
}
```

属性ルーティングのみを登録し、認証必須を既定とする。

### Global.asax

```aspx
<%@ Application Language="C#" Inherits="XmlWebApi.WebApiApplication" Codebehind="Global.asax.cs" %>
```

### Global.asax.cs

```csharp
using System.Web;
using System.Web.Http;
namespace XmlWebApi
{
    public class WebApiApplication : HttpApplication
    {
        protected void Application_Start()
        {
            GlobalConfiguration.Configure(WebApiConfig.Register);
        }
    }
}
```

### Product.cs

```csharp
namespace XmlWebApi.Models
{
    public class Product
    {
        public string ProductCode { get; set; }
        public string ProductName { get; set; }
        public int Price { get; set; }
    }
}
```

### ProductService.cs

```csharp
using System.Collections.Generic;
using XmlWebApi.Models;
namespace XmlWebApi.Services
{
    public class ProductService
    {
        public List<Product> GetProducts()
        {
            return new List<Product>
            {
                new Product { ProductCode = "P001", ProductName = "商品A", Price = 1000 },
                new Product { ProductCode = "P002", ProductName = "商品B", Price = 2000 }
            };
        }
    }
}
```

### PublicController.cs

```csharp
using System.Web.Http;
using System.Web.Http.Cors;
using XmlWebApi.Services;
namespace XmlWebApi.Controllers
{
    [EnableCors(origins: "https://portal-server", headers: "*", methods: "GET")]
    [RoutePrefix("api/public")]
    public class PublicController : ApiController
    {
        private readonly ProductService _service = new ProductService();
        [HttpGet, Route("status"), AllowAnonymous]
        public IHttpActionResult GetStatus() { return Ok("Running"); }
        [HttpGet, Route("products"), AllowAnonymous]
        public IHttpActionResult GetProducts() { return Ok(_service.GetProducts()); }
    }
}
```

### InternalController.cs

```csharp
using System.Web.Http;
using XmlWebApi.Services;
namespace XmlWebApi.Controllers
{
    [Authorize]
    [RoutePrefix("api/internal")]
    public class InternalController : ApiController
    {
        private readonly ProductService _service = new ProductService();
        [HttpGet, Route("products")]
        public IHttpActionResult GetProducts() { return Ok(_service.GetProducts()); }
        [HttpGet, Route("user")]
        public IHttpActionResult GetUser() { return Ok(User.Identity.Name); }
    }
}
```

必要に応じて `[Authorize(Roles = @"DOMAIN\ApiUsers")]` でADグループを制限する。

### XMLレスポンス例

```xml
<ArrayOfProduct>
  <Product><ProductCode>P001</ProductCode><ProductName>商品A</ProductName><Price>1000</Price></Product>
  <Product><ProductCode>P002</ProductCode><ProductName>商品B</ProductName><Price>2000</Price></Product>
</ArrayOfProduct>
```

名前空間等は省略した例。エラー応答はIIS等が生成する場合があり、必ずしもXMLとは限らない。

## 10. CORS対応

| 項目 | 例・方針 |
|---|---|
| ブラウザの画面URL | https://portal-server/app/ |
| Tomcat内部URL | http://tomcat-server:8080/app/ |
| API URL | https://iis-server/XmlWebApi/api/public/products |
| 許可オリジン | https://portal-server |
| 対象 | 匿名APIのみ |
| メソッド | GET |
| 認証情報 | 送信しない |
| 全オリジン許可 | 使用しない |

許可するのはブラウザから見える画面のオリジン（スキーム、ホスト、ポート）であり、Tomcat内部URLや画面のパスではない。サンプルの許可ヘッダーは `*` だが本番では必要に応じ限定する。Windows認証APIにはCORSを付与しない。単純なGETとAcceptヘッダーでは通常プリフライトは不要。独自ヘッダー等を追加する場合はOPTIONSがIISを通過することを検証する。

## 11. JavaScriptサンプル

```javascript
async function getProducts() {
    const response = await fetch(
        "https://iis-server/XmlWebApi/api/public/products", {
            method: "GET", mode: "cors", credentials: "omit",
            headers: { "Accept": "application/xml" }
        });
    if (!response.ok) throw new Error("HTTP Error: " + response.status);
    const xml = new DOMParser().parseFromString(await response.text(), "application/xml");
    if (xml.querySelector("parsererror")) throw new Error("XML Parse Error");
    return Array.from(xml.getElementsByTagName("Product")).map(p => ({
        productCode: p.querySelector("ProductCode").textContent,
        productName: p.querySelector("ProductName").textContent,
        price: Number(p.querySelector("Price").textContent)
    }));
}
getProducts().then(console.log).catch(console.error);
```

固定XML構造を前提とする例。実業務では欠損項目等への対応を追加する。

## 12. C#クライアント共通ライブラリとの連携

```csharp
// Windows認証用
var windowsClient = new HttpClient(new HttpClientHandler
{
    UseDefaultCredentials = true
});
// 匿名用
var anonymousClient = new HttpClient(new HttpClientHandler
{
    UseDefaultCredentials = false
});
```

System.Net.Httpを参照する。認証方式ごとにHttpClientを再利用し、呼び出しごとの生成を避ける。Windows認証用クライアントの接続先は信頼済みサーバーに限定する。

設定項目案：BaseUrl、UseDefaultCredentials、Timeout、ResponseFormat、RequestParameters。

## 13. 処理シーケンス

### 匿名API

```mermaid
sequenceDiagram
    participant T as Apache/Tomcat
    participant B as ブラウザ
    participant I as IIS
    participant A as Web API 2
    participant S as 共通Service
    B->>T: 画面取得
    T-->>B: HTML/JavaScript
    B->>I: GET /api/public/products (Origin)
    I->>A: 匿名アクセス
    A->>A: CORS・AllowAnonymous確認
    A->>S: データ取得
    S-->>A: List
    A-->>I: XML + CORSヘッダー
    I-->>B: 200 OK
    B->>B: XML解析・画面表示
```

### Windows認証API

```mermaid
sequenceDiagram
    participant C as C#クライアント
    participant I as IIS
    participant A as Web API 2
    participant S as 共通Service
    C->>I: GET /api/internal/products
    I-->>C: 401 認証要求
    C->>I: Windows認証の応答
    I->>A: 認証済みリクエスト
    A->>A: Authorize確認
    A->>S: データ取得
    S-->>A: List
    A-->>I: XML
    I-->>C: 200 OK
```

認証通信は簡略化している。Kerberos・NTLMや接続再利用により実際の手順は異なる。

## 14. セキュリティ・運用上の注意

- CORSは認証ではない。匿名APIはcurl、PowerShell、C#、ブラウザ直接アクセス等からも利用できる。
- 許可されないオリジンでも単純GETがサーバーに到達する場合がある。CORSは主にレスポンスの読み取りを制限する。
- 匿名APIは公開可能な参照情報に限定し、更新系・機密情報は原則公開しない。
- ブラウザから直接接続するためTomcatサーバーのIPだけを許可する方式は不可。必要なら社内ネットワーク範囲を制限する。
- HTTPSと信頼されたサーバー証明書を使用する。HTTPS画面からHTTP APIへのアクセスは混在コンテンツ制限を受ける。
- 既存画面のCSP connect-srcがAPIへの接続を許可するか確認する。CSPが拒否する場合、IIS側のCORSだけでは解決できない。
- DB接続ユーザーとWindows認証利用者を区別する。偽装なしの場合は通常アプリケーションの実行ID等で接続する。
- IIS移行時はURL単位の認証設定も移行する。

## 15. PoCと試験

DBアクセスや業務ロジックは対象外とし、固定XMLで認証とCORSを先に検証する。

### PowerShell試験（Windows PowerShell）

```powershell
$base = 'https://iis-server/XmlWebApi/api'
Invoke-WebRequest -Uri "$base/public/products" -UseBasicParsing
Invoke-WebRequest -Uri "$base/internal/products" -UseBasicParsing
Invoke-WebRequest -Uri "$base/internal/products" -UseDefaultCredentials -UseBasicParsing
Invoke-WebRequest -Uri "$base/internal/user" -UseDefaultCredentials -UseBasicParsing
```

認証なしの内部APIは401となり、PowerShellでは例外として表示されることがある。

### チェックリスト

| No. | 試験項目 | 期待結果 | 結果 |
|---|---|---|---|
| 1 | 匿名API・認証なし | 200 | 未実施 |
| 2 | Windows API・認証なし | 401、Windows認証要求 | 未実施 |
| 3 | Windows API・有効な認証 | 200 | 未実施 |
| 4 | Windows API・ユーザー取得 | DOMAIN\\username | 未実施 |
| 5 | 匿名API・認証状態 | IsAuthenticated=false | 未実施 |
| 6 | 匿名URL配下のAllowAnonymous未指定API | 401 | 未実施 |
| 7 | 許可オリジンの画面から取得 | XML取得成功 | 未実施 |
| 8 | 未許可オリジンの画面から取得 | ブラウザで読み取り拒否 | 未実施 |
| 9 | 匿名APIのXML | 正常なXML | 未実施 |
| 10 | Windows APIのXML | 正常なXML | 未実施 |
| 11 | CSP・HTTPS・証明書 | 通信拒否なし | 未実施 |
| 12 | 必要時のOPTIONS | プリフライト成功 | 未実施 |
| 13 | IIS再起動 | 設定維持 | 未実施 |
| 14 | 意図しないURL・認証回避 | 保護対象データ取得不可 | 未実施 |
| 15 | 無効なWindows認証情報 | 401 | 未実施 |

No.5、6はPoC専用の診断APIを一時追加して確認し、本番では削除する。No.12は必要な場合のみ実施する。

## 16. 開発手順

1. 固定XMLを返すPoCプロジェクト作成。
2. IISのURL単位認証設定。
3. PowerShell・C#で認証動作確認。
4. 匿名APIのCORS設定。
5. 既存画面からJavaScriptで確認。
6. 試験結果・制約事項を文書化しレビュー。
7. 共通開発テンプレート化。
8. 業務APIの実装。

## 17. 参考資料

- [IIS Windows認証](https://learn.microsoft.com/ja-jp/iis/configuration/system.webServer/security/authentication/windowsAuthentication/)
- [IIS 匿名認証](https://learn.microsoft.com/ja-jp/iis/configuration/system.webServer/security/authentication/anonymousAuthentication/)
- [ASP.NET Web APIの認証と承認](https://learn.microsoft.com/ja-jp/aspnet/web-api/overview/security/authentication-and-authorization-in-aspnet-web-api)
- [Web API 2のCORS](https://learn.microsoft.com/ja-jp/aspnet/web-api/overview/security/enabling-cross-origin-requests-in-web-api)
- [MDN Fetch API](https://developer.mozilla.org/ja/docs/Web/API/Fetch_API)

## 18. 結論と未検証事項

単一プロジェクト・単一IISアプリケーションでURL単位に認証を切り替え、匿名APIのみCORSを許可する方式を第一候補とする。Apache・Tomcatのサーバー設定は変更しない。クライアント共通ライブラリとサーバー共通テンプレートは別の開発資産として管理する。

本資料は検討段階の設計案であり、ビルド・IIS実機試験は未実施。特に物理フォルダのないURLへのIIS認証設定、ASP.NET承認設定の継承、CSPを確認する。URL単位の設定が成立しない場合は、同一コードを別IISアプリケーションへ配置する方式も代替候補とする。CSPで拒否され変更もできない場合は、現在の制約のまま直接呼び出しを実現できない可能性がある。
