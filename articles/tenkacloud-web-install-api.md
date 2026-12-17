---
title: "Web Install APIがMacにアプリを作る仕組みをChromiumのコードから追う"
emoji: "📲"
type: "tech"
topics: ["pwa", "chrome", "javascript", "cloudflare", "tenkacloud"]
published: false
---

TenkaCloudは、ブラウザからクラウドやセキュリティの演習を始められるOSSです。初めての人には、URLを開くだけで試してもらいたい。一方、何度も使うなら、毎回URLを探さずMacのDockから開けると便利です。[Web Install APIの紹介記事](https://www.publickey1.jp/blog/26/webweb_install_apichromeedge.html)を読んで、トップページに任意のインストールボタンを置くことにしました。

作っている途中で気になったのが、「インストールしたアプリは、Macのどこから起動するのか」です。ブラウザのタブとアプリの名前が同じだと、検索結果だけではどちらを開こうとしているのか分かりにくい。この違いは実装にも表れます。サーバーが配るのはいつものWebページで、Macに起動用のアプリを登録するのはブラウザです。

この記事では、[TenkaCloudの試作PR](https://github.com/susumutomita/TenkaCloud/pull/3656)を入り口に、インストールの裏側を追います。クリックが届く先、Chromeに保存される情報、Macが起動するプログラムの順です。試作は[Cloudflare Pagesのプレビュー](https://b6f7dd88.tenkacloud-www.pages.dev/?lang=ja)で配信しています。本番サイトへの反映はまだです。

## Chromeの中で何が起きるか

TenkaCloud側が行うのは、クリック時に`navigator.install()`を呼ぶところまでです。その先を担当するのは、同じChromeの中でも別々のプロセスです。ページのJavaScriptを動かすレンダラープロセスはインストールを要求します。確認画面を出してアプリを登録するのは、ブラウザプロセスです。macOSから起動するときは、Chromeが作った小さな起動用プログラムを経由します。

以下は[Chromium 158.0.8127.89](https://github.com/chromium/chromium/tree/158.0.8127.89)の引数なしの経路を追った図です。TenkaCloudのサーバーに、インストールを実行するAPIはありません。

```mermaid
sequenceDiagram
  actor U as 利用者
  participant R as Blinkのレンダラー
  participant B as Chromeのブラウザプロセス
  participant D as Chromeのプロファイル
  participant M as macOS
  U->>R: ページのボタンを押す
  Note over R: 権限と直近のユーザー操作を検査
  R->>B: Mojoで現在のページのインストールを要求
  B->>R: ページに紐づくマニフェストを取得
  R-->>B: 解析したマニフェスト
  B->>D: アプリIDでインストール済みか確認
  B-->>U: 新規ならブラウザのインストール確認
  U->>B: 承認
  B->>D: アイコンとアプリ情報を保存
  B->>M: 起動用のアプリバンドルを配置
  U->>M: FinderやDockから起動
  M->>B: app shimからアプリIDを送る
  B-->>U: Webサイトを専用ウィンドウで開く
```

### クリックはインストール命令ではなく、ブラウザへの要求

Blinkの[`NavigatorWebInstall::InstallImpl`](https://github.com/chromium/chromium/blob/158.0.8127.89/third_party/blink/renderer/modules/web_install/navigator_web_install.cc#L79-L105)は、まず利用条件を確認し、直近のユーザー操作を表す一時的なフラグを消費します。フラグがなければ`NotAllowedError`です。HTTPSなどの[安全なコンテキストへの制限](https://github.com/chromium/chromium/blob/158.0.8127.89/third_party/blink/renderer/modules/web_install/navigator_web_install.idl#L8-L13)に加えて、[Permissions Policyとトップレベルの文書かどうか](https://github.com/chromium/chromium/blob/158.0.8127.89/third_party/blink/renderer/modules/web_install/navigator_web_install.cc#L207-L253)も確認します。APIが存在しても、どのページからでも呼べるわけではありません。

条件を満たすと、Chrome内のプロセス間通信で使うMojoを通じて、ブラウザ側のサービスへ処理を渡します。引数なしの場合、ここで送るのはマニフェストの本文ではなく、現在の文書を対象とする要求です。ブラウザ側の[`WebInstallServiceImpl`](https://github.com/chromium/chromium/blob/158.0.8127.89/chrome/browser/web_applications/web_install_service_impl.cc#L638-L734)は、ページに関連付けられたマニフェストを取得し、解析結果やアイコン、明示した`id`を確認します。同じ文書から呼ぶ経路では、マニフェストから得たIDと文書のオリジンが一致することも確認します。マニフェストが見つからない場合や、検査を通らない場合は`DataError`になります。

### 名前やアイコンのほかに、内部のアプリIDを持つ

Chromeがインストール済みかどうかを調べる鍵は、マニフェストの`id`から作った内部のアプリIDです。同じ`id: "/tenkacloud"`でも、オリジンに応じて別のURLに解決されます。プレビューでの識別子は`https://b6f7dd88.tenkacloud-www.pages.dev/tenkacloud`です。本番では`https://tenkacloud.com/tenkacloud`になります。これらは識別子であって、クリックして開くURLではありません。開くページは別の`start_url`で決まります。

Chromiumでは、解決済みの識別子をSHA-256で2回ハッシュします。2回目は、1回目の生のダイジェストを入力します。その先頭16バイトを16進数にし、各桁を`a`から`p`に置き換えた32文字がアプリIDです。以下は[ID生成](https://github.com/chromium/chromium/blob/158.0.8127.89/chrome/browser/web_applications/app_id_helpers.cc#L25-L41)と[文字への変換](https://github.com/chromium/chromium/blob/158.0.8127.89/components/crx_file/id_util.cc#L24-L57)を説明用に書き直したものです。PWA側でこの計算をする必要はありません。

```python
from hashlib import sha256

def chromium_app_id(resolved_manifest_id):
    first = sha256(resolved_manifest_id.encode("utf-8")).digest()
    short_hex = sha256(first).digest()[:16].hex()
    return short_hex.translate(str.maketrans(
        "0123456789abcdef", "abcdefghijklmnop"
    ))

for origin in (
    "https://b6f7dd88.tenkacloud-www.pages.dev",
    "https://tenkacloud.com",
):
    print(chromium_app_id(f"{origin}/tenkacloud"))
```

出力は上からプレビュー、本番です。実際のMacから読み出した値ではなく、上のソースコードに沿った計算値です。

```text
kpldpopgimjcepbmapgchhopccbmmlak
mbnoacamdojinpeghpdddohpjlnplfmn
```

[ブラウザ側はこのIDでインストール済みアプリを探します](https://github.com/chromium/chromium/blob/158.0.8127.89/chrome/browser/web_applications/web_install_service_impl.cc#L764-L807)。登録済みのアプリなら、そのアプリを開く経路へ進みます。すでに専用ウィンドウにいるときは起動処理を重ねません。登録がなければ、ここで新規インストールの確認画面を出します。プレビューで追加したアプリは、本番を公開しても自動では移りません。登録された起動先はプレビューのままなので、プレビューを削除するとそのアイコンからは開けなくなります。

### 先にChromeのプロファイルへ保存し、そのあとMacに入口を作る

利用者が承認すると、[インストール処理](https://github.com/chromium/chromium/blob/158.0.8127.89/chrome/browser/web_applications/commands/fetch_manifest_and_install_command.cc#L661-L700)が確定処理を開始します。[確定処理](https://github.com/chromium/chromium/blob/158.0.8127.89/chrome/browser/web_applications/jobs/finalize_install_or_update_job.cc#L627-L698)では、アイコンなどを保存してから、名前、起動URL、表示モードなどのアプリ情報をChromeのプロファイルに登録します。その[データベース書き込みが終わったあと](https://github.com/chromium/chromium/blob/158.0.8127.89/chrome/browser/web_applications/jobs/finalize_install_or_update_job.cc#L745-L831)に、OS向けのショートカット作成などへ進みます。Chromeのアプリ一覧とFinderのファイルは、同じものを別の名前で表示しているわけではありません。前者はChromeの登録、後者はOSから起動するためのファイルです。

Macの[`WebAppShortcutCreator`](https://github.com/chromium/chromium/blob/158.0.8127.89/chrome/browser/web_applications/os_integration/mac/web_app_shortcut_creator.mm#L659-L755)は、Chrome自身が持っている`app_mode_loader`という起動用プログラムと、`Info.plist`のひな型をコピーして`.app`を作ります。[ひな型にはアプリID、名前、URLなどを書き込みます](https://github.com/chromium/chromium/blob/158.0.8127.89/chrome/browser/web_applications/os_integration/mac/web_app_shortcut_creator.mm#L874-L929)。TenkaCloudのHTMLやJavaScriptをMac用にコンパイルするわけでも、Chrome本体をアプリごとに複製するわけでもありません。

この起動用アプリをChromiumではapp shimと呼びます。FinderやDockから起動すると、[shimがMojoでChromeにアプリIDやプロファイル情報を伝え](https://github.com/chromium/chromium/blob/158.0.8127.89/chrome/app_shim/app_shim_controller.mm#L645-L677)、[Chrome側が対応するアプリを開きます](https://github.com/chromium/chromium/blob/158.0.8127.89/chrome/browser/apps/app_shim/app_shim_manager_mac.cc#L849-L884)。専用のウィンドウに見えても、ページの描画や通信を担当するのはChromeです。だから、今回のようにオフライン用の仕組みを追加していないサイトでは、アイコンが残っていても配信先がなくなれば開けません。

### ブラウザを変えると、ボタンが出ないことがある理由

Blinkが入口を持っていても、その先で確認画面を出す処理、プロファイルへ記録する処理、OSに登録する処理が必要です。Chromiumをベースにしているだけでは、製品がその経路を提供しているかまでは分かりません。また、Chrome自身でも、[マニフェストの検証後にプロファイルでインストールできるかを確認](https://github.com/chromium/chromium/blob/158.0.8127.89/chrome/browser/web_applications/web_install_service_impl.cc#L737-L761)します。シークレットやゲストなど、インストールを提供しないプロファイルでは先に進みません。この違いが、ボタンの表示、確認画面、Macへの登録を別々に検証する理由です。

## 配信側で変える箇所

この試作にALBはありません。すでにCloudFrontとALBを通してWebアプリを提供している場合も、配信するファイルを既存のHTTPS公開URLから取得できるようにすれば同じです。例えば、HTMLとマニフェストはCloudFrontの静的オリジンから配り、`/api/*`は既存のALBに転送する構成なら、インストール用のファイルを静的オリジンへ追加します。HTMLもALBの先で配っているなら、そのアプリに静的ファイルを追加します。インストールのためにALBを公開したり、別のポートを開けたりする必要はありません。

ここで変えるのは起動の入口だけです。APIの認証や認可には、引き続き既存の仕組みが必要です。[別記事：公開ALBを非公開にするための安全な移行手順](https://github.com/susumutomita/zenn-article/blob/9dbefae68ef6090f30ef2b5680a421aae791976f/articles/cloudfront-internal-alb-four-stage-migration.md)で扱ったオリジンの保護とも切り離して考えられます。

## 1. マニフェストで、アプリの名前と起動先を決める

日英のトップページで同じマニフェストを参照します。どちらから追加しても、同じサイトの同じアプリとして扱うためです。

```html
<link rel="manifest" href="./manifest.webmanifest" />
<button type="button" id="install-app" hidden>
  アプリとしてインストール
</button>
<span id="install-app-status" role="status"></span>
<script src="./install-app.js" defer></script>
```

[試作のマニフェスト](https://github.com/susumutomita/TenkaCloud/blob/27dbd1ab101bb74a5f67d1f099679ee936751f65/landing/manifest.webmanifest)は次のとおりです。アイコンにはTenkaCloudの既存デザインを使いました。

```json
{
  "id": "/tenkacloud",
  "name": "TenkaCloud",
  "short_name": "TenkaCloud",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#0753b3",
  "icons": [
    { "src": "./assets/png/appicon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "./assets/png/appicon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

名前を付けるだけなら簡単ですが、歯止めになるのは次の3項目です。

| 項目 | 何を決めるか | この試作での扱い |
| --- | --- | --- |
| `id` | ブラウザから見たアプリの識別子 | 起動URLとは別に固定する |
| `start_url` | アプリアイコンを押したときの起動先 | 各言語ページではなく、配信先のトップに戻す |
| `scope` | アプリの範囲として扱うURL | 配信先のトップと、その配下を範囲にする |

`display: "standalone"`はウィンドウの表示方法です。URLの範囲を指定する`scope`も含め、認証やアクセス制御を行う項目ではありません。[Web Application Manifest仕様](https://www.w3.org/TR/appmanifest/)

## 2. ボタンを押した瞬間にインストールを要求する

ページには最初から`hidden`を付け、インストールを開始できる場合だけボタンを表示します。ユーザーエージェント文字列でブラウザを判定するのではなく、`navigator.install`が使えるかを確認します。インストール済みのウィンドウで、もう一度インストールを勧める必要もありません。

Web Install APIにはブラウザがコントロールを描画する`<install>`要素もあります。今回はトップページのボタンと見た目をそろえ、日英の文言やエラー表示も既存のページ側で扱いたかったので、通常のボタンから`navigator.install()`を呼ぶ方法を選びました。どちらの方法でもインストールの確認を出すのはブラウザです。

実際の処理のうち、新APIの経路を抜き出すと次のようになります。引数なしの`navigator.install()`は、現在のページに関連付けたマニフェストを使います。今回のように自サイトを追加するだけなら、別サイトのマニフェストURLを引数で渡す必要はありません。

```js
const button = document.querySelector("#install-app");
const status = document.querySelector("#install-app-status");

const canInstall =
  window.isSecureContext &&
  typeof navigator.install === "function" &&
  !window.matchMedia("(display-mode: standalone)").matches;

if (canInstall) {
  button.hidden = false;

  button.addEventListener("click", async () => {
    if (button.disabled) return;
    button.disabled = true;
    status.textContent = "";

    try {
      await navigator.install();
      button.hidden = true;
    } catch (error) {
      if (error?.name !== "AbortError") {
        status.textContent =
          "インストールできませんでした。このままブラウザで使えます。";
      }
    } finally {
      button.disabled = false;
    }
  });
}
```

インストールの要求には、クリックなどのユーザー操作が必要です。クリックを受けてからAPIや設定を取りに行き、その応答を待って確認画面を出す形にはしていません。また、連打で確認画面を重ねず、キャンセルしてもそのままサイトを使えるようにします。APIの完了は、すでに入っているアプリを開く操作だった場合もあるため、完了しただけで「新しいアプリを作成した」とは表示しません。[Chrome for Developers：Webアプリのインストール](https://developer.chrome.com/docs/modern-web-guidance/guides/pwa/install-web-app)

[実際のJavaScript](https://github.com/susumutomita/TenkaCloud/blob/27dbd1ab101bb74a5f67d1f099679ee936751f65/landing/install-app.js)には、もう1本の経路もあります。新APIを使わない場合は、ブラウザから`beforeinstallprompt`イベントが届いたときにだけ、それを保持してボタンを出します。クリックされたときに保持していたイベントの`prompt()`を呼び、結果を読みます。イベントが一度も届かない環境では、ボタンを出しません。インストールは演習を始める条件にしていないので、どの環境でも通常の閲覧やゲームへの入口はそのままです。

## 3. 配信、確認画面、Macへの登録を別々に確認する

HTMLにボタンがあっても、インストールが通ったとは限りません。確認するときは、結果を次の順に分けます。

### 配信ファイル

HTTPSでページを開き、マニフェストと両方のPNGが取得できることを確かめます。CDNのルールで、存在しないマニフェストへのリクエストにHTMLが返ると、HTTP 200でもインストールに使えません。開発者ツールの「Application」から、マニフェストの名前、アイコン、起動URLを確認します。

### 確認画面

対応ブラウザでボタンを押し、ブラウザの確認画面が開くことと、キャンセルしても元のページを使えることを確認します。新APIは[デスクトップ版Chrome・Edge 158以降](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/)で使えますが、管理ポリシーなどでインストールできない場合もあります。

ボタンが出ないときは、ブラウザ名だけで判断せず、開発者ツールのコンソールで次を確かめます。

```js
({
  secureContext: window.isSecureContext,
  webInstall: typeof navigator.install,
  standalone: matchMedia("(display-mode: standalone)").matches,
})
```

`webInstall`が`undefined`なら、そのブラウザでは新APIを呼べません。従来のインストールイベントも届かなければ、試作はボタンを表示しません。Mac版Diaは[v1.61.0でChromium M159を採用](https://www.diabrowser.com/changelog/mac/1-61-0)していますが、エンジンのバージョンだけでは製品としてどの機能を有効にしているか分かりません。Diaからのインストールは未確認です。

### 登録と再起動

承認したら、Chromeなら`chrome://apps`、Edgeなら`edge://apps`でアプリの登録を確認します。一度ウィンドウを閉じ、一覧から起動し直して、アドレスバー付きのタブではなく専用ウィンドウになり、想定したオリジンを開くことを確かめます。[Chromeのアプリ管理](https://support.google.com/chrome/answer/9658361)・[Edgeのアプリ管理](https://support.microsoft.com/en-us/edge/install-manage-or-uninstall-apps-in-microsoft-edge)

MacでChromeを使う場合、起動用の`.app`の保存先は通常、ホームフォルダ内の`~/Applications/Chrome Apps.localized/`です。Finderで`⌘ + Shift + G`を押し、パスを貼り付けると開けます。サイドバーの「アプリケーション」で開くMac全体の`/Applications`とは別の場所です。[Chromiumの実装](https://chromium.googlesource.com/chromium/src/%2B/f09879c95360444f3e5253cc64617475f229f4fb/chrome/browser/web_applications/os_integration/web_app_shortcut_mac.h)

Chromeで追加したあとは、Finderで見つけたアプリの`Contents/Info.plist`を読むと、起動用のファイルとサイトの関係を照合できます。次は保存先がデフォルトのときの例です。Finderでファイル名が異なる場合は、実際のパスに置き換えます。

```bash
app="$HOME/Applications/Chrome Apps.localized/TenkaCloud.app"
for key in CFBundleExecutable CrAppModeShortcutID CrAppModeShortcutURL; do
  plutil -extract "$key" raw "$app/Contents/Info.plist"
done
```

`CFBundleExecutable`はmacOSが実行するプログラム、`CrAppModeShortcutID`はChromeの内部ID、`CrAppModeShortcutURL`はアプリのURLです。プレビュー版なら、識別子とURLは本番版のものと異なります。これらは[Chromiumのplist生成処理](https://github.com/chromium/chromium/blob/158.0.8127.89/chrome/browser/web_applications/os_integration/mac/web_app_shortcut_creator.mm#L874-L929)をもとにした確認方法です。この記事の環境で、実際のMacから値を採取した結果ではありません。

## スマホではブラウザのメニューから追加する

ホーム画面にアイコンを置くだけなら、スマホでも同じURLを使えます。iPhoneのSafariでは「共有」から「ホーム画面に追加」を選び、「ウェブアプリとして開く」をオンにして追加します。[Appleの手順](https://support.apple.com/ja-jp/guide/iphone/iphea86e5236/27/ios/27)

AndroidのChromeでは、アドレスバー横のメニューからインストールを選びます。[Android版Chromeの手順](https://support.google.com/chrome/answer/9658361?co=GENIE.Platform%3DAndroid&hl=ja)サイト内にボタンが見当たらなければ、ブラウザのメニューを開いて確認してください。ただし、この試作をiPhoneとAndroidの実機で追加し、起動するところまでは試していません。

## この試作で確認した範囲

今回のPRでは、ボタンの表示条件、クリック時のAPI呼び出し、二重起動の防止、キャンセル、従来APIへの切り替えを[自動テスト](https://github.com/susumutomita/TenkaCloud/blob/27dbd1ab101bb74a5f67d1f099679ee936751f65/scripts/landing/install-app.test.ts)で確認しました。プレビューのHTML配信も確認済みです。一方、検証に使ったクラウドブラウザではボタンが表示されず、Macでのインストール承認からDockでの再起動までは未確認です。自動テストが確認したのはWebページ側の処理で、OSへの登録ではありません。

TenkaCloudの試作では、オフライン対応やService Workerの追加は行っていません。利用者がDockから開く場合も、配信先のWebサイトにアクセスします。起動用の入口を増やすだけなら、いまのWeb配信を使い続けられます。
