---
title: "ブラウザだけでクラウド障害演習を作る：LinuxとAWS互換コンソールをどうつないだか"
emoji: "🧊"
type: "tech"
topics: ["linux", "wasm", "aws", "tenkacloud"]
published: false
---

寿司店の冷蔵庫が、遠隔から70℃に設定されました。プレイヤーはまず設定を4℃に戻して寿司ネタを守ります。ただ、温度を戻しただけでは、クラウドからまた書き換えられるかもしれません。ログを調べ、温度を扱うアプリやクラウドの設定を直し、厨房に計測値が届くところまで確かめます。これが、クラウド障害対応を体験するゲームの舞台です。

[「冷蔵庫をハッキングから守れ！」を遊ぶ](https://tenkacloud.com/keep-it-cold/?lang=ja)

初級編では、温度を4℃に戻しても再び70℃に書き換わります。動画では、再発をログで確認するところまでを収録しています。

https://www.youtube.com/watch?v=PFSLLYyL_QE

[TenkaCloud](https://github.com/susumutomita/TenkaCloud)は、クラウドの問題をチームで解いて競うためのOSSです。今回は大会のために環境を用意するのではなく、URLを開くだけで一人でも障害対応を試せるようにしたかった。そこで、同じ冷蔵庫を題材に二つの遊び方を用意しました。初級編は画面をクリックしながら復旧の流れを体験するモードです。上級編は同じ画面からLinuxのターミナルやAWS互換コンソールを開き、自分でログを読んだり設定を変えたりします。どちらにもAWSアカウントは要りません。

初級編の試遊では、光る場所を順番に押してクリアできても、何を直したのか分からなかったという感想がありました。上級編では、ボタンを押したことを正解にせず、操作の結果を見て判定します。たとえば、ファイルを置くS3の公開設定を直す場面では、保存ボタンを押しても、一部の設定が開いたままなら復旧にはしません。AWS互換コンソールで保存した設定を、ゲームが同じシミュレーターから読み戻します。

[以前の開発日記](https://zenn.dev/bull/articles/tenkacloud-simulator-devlog-20261126#ブラウザだけで競技を動かす)では、ブラウザ内のLinuxで演習を動かす案を書きました。今回はそれを一つのゲームで試した実装の話です。Linuxのターミナル、AWS互換コンソール、ゲームの復旧判定は別々に動きます。それでも、三つが同じ演習環境を操作しているようにするにはどうつなげばいいのか。まずは、演習環境をどこで動かすかから決めました。

## ブラウザにLinuxを持ち込み、端末からシェルにつなぐ

URLを開くだけで遊べるようにするには、まずシェルとSimulatorをどこで動かすかを決める必要がありました。リモートのLinuxに接続する手もありますが、それだと試しに来た人にも個別環境を払い出し、回収まで運営側で面倒を見ます。今回動かしたいのは、普通のシェルと、すでにGoで作っていた [TenkaCloud Simulator](https://github.com/susumutomita/TenkaCloudSimulator) です。そこで [v86](https://github.com/copy/v86) で x86 のLinuxをブラウザ内に起動し、その中で32ビット向けにビルドしたSimulatorを動かすことにしました。ゲーム画面はブラウザのページに残します。

### WASMで動かすのは、Linuxではなくx86マシン

[v86](https://github.com/copy/v86)は、ブラウザ内にx86のPCを再現するエミュレーターです。ゲストのx86命令を実行し、一部を実行時にWASMへ変換します。ページが読み込む `v86.wasm` はそのエミュレーターで、Linuxのカーネルは別ファイルの `buildroot-bzimage68.bin` です。LinuxやGoのSimulatorを、ブラウザ向けにWASMへ移植したわけではありません。

起動するコードは次の形です。ファイル名は配信時のもの、`absolute()` はこのJavaScriptファイルからの相対パスを解決する関数です。コード例は、関係する部分だけを抜き出しています。

```js
const vm = new V86({
  wasm_path: absolute("v86.wasm"),
  bios: { url: absolute("seabios.bin") },
  vga_bios: { url: absolute("vgabios.bin") },
  bzimage: { url: absolute("buildroot-bzimage68.bin"), async: false },
  memory_size: 640 * 1024 * 1024,
  filesystem: {},
  autostart: true,
  cmdline: "tsc=reliable random.trust_cpu=on noapic nolapic console=ttyS0",
});
```

`filesystem: {}` で、ページとゲストがファイルを受け渡す領域も用意します。ゲストの起動処理はこの領域を 9P で `/mnt` にマウントし、`ttyS0` にシェルを出します。ページはシリアルに最初のプロンプトが出るのを待ち、配信ファイルを取得・検証して `vm.create_file()` で共有領域へ置きます。たとえばページから `/practice-start.sh` に置いたファイルは、ゲストから `/mnt/practice-start.sh` として見えます。

```js
await vm.create_file("/practice-start.sh", encoder.encode(boot));
vm.serial0_send(". /mnt/practice-start.sh\n");
```

このスクリプトが、`linux/386` 向けにビルドしたSimulatorと補助バイナリを `/tmp` にコピーします。Simulatorを起動するのは次の一行です。

```sh
GOMAXPROCS=1 GOMEMLIMIT=350MiB /tmp/simulator \
  -listen 127.0.0.1:4566 -token-file /tmp/keep-token >/tmp/sim.log 2>&1 &
```

Linuxが立ち上がっただけでは、まだ演習を始められません。Simulatorの応答を確認し、冷蔵庫の初期データを入れて、共有ファイルを監視する `console-op --mailbox` を起動します。その後、シェルに `PRACTICE_TOOLS_READY` を出し、ページが準備完了と判断します。[v86の起動とゲストの準備](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/shared-practice.mjs#L69-L98)・[9Pマウントとシリアル端末の設定](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/build/install-practice-serial.sh)・[ゲスト用バイナリのビルド](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/build/build-guest-tools.sh)

### xtermはゲストの入出力を表示する

xterm自体はシェルではありません。キーボード入力をエミュレーターのシリアルポートへ送り、ゲストから来た出力をxtermへ返します。次は入出力だけを抜き出した例です。実装では送信を1 KiBずつに分け、受信も描画フレームごとにまとめています。

```js
const input = terminal.onData((text) => {
  const bytes = new TextEncoder().encode(text);
  vm.serial0_send(String.fromCharCode(...bytes));
});
const output = (byte) => terminal.write(Uint8Array.of(byte));
vm.add_listener("serial0-output-byte", output);
```

`pwd` や `ls` を実行するのは `ttyS0` につながったLinuxのシェルです。再挑戦するときは端末と入出力のリスナーを片付け、ゲストも起動し直します。[端末の入出力コード](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/serial-display.mjs#L55-L83)

ターミナルはシリアルでゲストにつながりました。一方、AWS互換コンソールが操作するのは、ゲスト内でHTTPを待ち受けるSimulatorです。こちらには、ブラウザから別の経路を用意する必要がありました。

## ブラウザから見て、ゲストのlocalhostは別の場所にある

SimulatorはLinuxの中で `127.0.0.1:4566` を listen します。ところが、ページのJavaScriptで同じアドレスに `fetch` しても、そこにいるのはゲストではありません。それぞれの `127.0.0.1` が指している場所が違うので、CORSの設定を変えても届きません。

汎用のネットワーク接続を通すことも考えられますが、このコンソールが必要とするのは、演習用のバケットの設定やLambdaの保存など、限られた操作です。一方で、Linuxのシェルはすでにシリアルを通して使えています。そこで、コマンドを打つ道はそのまま残し、コンソールはv86の共有ファイルを経由してゲスト内のGoヘルパーへ要求を渡すことにしました。ヘルパーが、同じLinuxの中で待っているSimulatorのAPIを呼びます。

```mermaid
flowchart TB
  subgraph Page["ブラウザ側"]
    Terminal["ターミナル（xterm）"]
    Console["AWS互換コンソール"]
    Recovery["復旧判定（ブラウザ）"]
    Worker["Python Worker"]
    Game["ゲーム画面"]
  end
  subgraph Guest["v86内のLinux"]
    Shell["Linuxシェル"]
    Helper["Goヘルパー"]
    Simulator["TenkaCloud Simulator"]
  end
  Terminal <-->|シリアルTTY| Shell
  Console <-->|共有ファイル| Helper
  Recovery <-->|共有ファイル：設定と保存済みコード| Helper
  Helper <-->|ゲスト内のHTTP API| Simulator
  Recovery -->|保存済みコードと検証用の入力| Worker
  Worker -->|計測値の実行結果| Recovery
  Recovery -->|実行結果とS3・IAMの設定を照合| Game
```

v86のWASMが担当するのはゲストCPUのエミュレーションで、Simulatorはその中のLinuxプロセスです。復旧を判定するのはページ側です。ページが共有ファイル経由で保存済みのコードとS3・IAMの設定を読み戻し、コードだけを別のPython/WASI Workerで試します。そこで得た実行結果と設定をページ側で突き合わせて、ゲームに返します。[復旧判定のコード](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/shared-practice.mjs#L153)

共有ファイルを使うときは、要求と応答が別の操作と混ざらないようにします。たとえば17番のS3設定保存なら、ブラウザは `console-request-17.json` を置き、Go側は17番のファイルだけを読みます。応答は一度別名で書いて閉じ、書き終わってからブラウザの待っている名前に変更します。

```mermaid
sequenceDiagram
  participant Web as ブラウザ
  participant Files as 共有ファイル
  participant Guest as Goヘルパー
  Web->>Files: console-request-17.json を置く
  Guest->>Files: 17番の要求を読む
  Guest->>Guest: ゲスト内のSimulator APIを呼ぶ
  Guest->>Files: .console-part-17 に応答を書き切る
  Guest->>Files: console-reply-17.json にリネーム
  Web->>Files: 17番の完成した応答を読む
  Web->>Web: AWS互換コンソールに結果を返す
```

### S3の読み取り1回を、コードで追う

例として、S3のアクセス許可画面でブロック設定を読み込むときの経路を追います。コンソールは通常の `fetch` と同じように `request(path, options)` を呼びますが、埋め込み版には `consoleRequest(vm)` を直列化して渡しています。画面側のリクエストは、次の順で処理されます。

```js
// path = "/" + practiceBucket + "?publicAccessBlock"、method = "GET"
const op = consoleOperation(path, options);   // { kind: "s3-read" }
const id = ++sequence;
await vm.create_file(
  `/console-request-${id}.json`,
  new TextEncoder().encode(JSON.stringify(op)),
);
```

共有ファイルに入るのは `{"kind":"s3-read"}` です。ブラウザからURLや認証情報を渡して、Goがそのまま中継する仕組みではありません。ゲスト側で操作名を見て、対象を演習用バケットに固定したHTTPリクエストを組み立てます。次はS3の読み取りに関わる部分をつないだ抜粋です。認証に使う一時トークンもゲスト内のファイルから読み、ページには返しません。

```go
// storageRequest: s3-read の場合
method, path = http.MethodGet, "/"+exerciseBucket+"?publicAccessBlock"

// performStorage: 実際にHTTPを送る
req, err := http.NewRequest(method, endpoint+path, bytes.NewReader(body))
if err != nil {
    return 500, nil, errOperation
}
req.Header.Set("X-Simulator-Token", token)
req.Header.Set("X-Simulator-Service", "s3")
response, err := client.Do(req)
```

ここでの `endpoint` が、ゲスト内で起動した `http://127.0.0.1:4566` です。**SimulatorをHTTPで呼ぶのは、ページではなくLinux上のGoプロセス**です。Goはステータスと本文を応答ファイルに書き、ページがそれを読みます。S3の読み取りではXMLを `Response` として画面に返すので、コンソールは下の通信路がHTTPか共有ファイルかを意識せず表示できます。[画面への接続](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/shared-practice.mjs#L127-L157)・[操作名への変換](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/console-contract.mjs#L1-L29)・[S3へのHTTPリクエスト](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/guest/storage.go#L32-L76)・[応答の変換](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/console-mailbox.mjs#L42-L59)

ファイル名に番号を付けるのは、16番の古い応答を17番の成功と取り違えないためです。最後にリネームするのは、ブラウザが書きかけのJSONを読まないようにするため。ブラウザ側は操作を一つずつ送り、ゲスト側も同じ順に処理します。

困るのは、応答を待っている途中でタイムアウトしたときです。書き込みが済んだのに応答だけ受け取れなかったかもしれません。タイムアウトを「保存失敗」と決めつけて再送すると、何が残っているのか分からなくなります。この演習では、応答が確認できなくなった時点でその通信路の利用を止め、演習環境の再起動を案内します。作業をやり直すことになるので使い勝手との引き換えですが、確認できていない更新を勝手に再送しないほうを選びました。

共有ファイル経由で受け付けるのは、コンソールが使う操作とその引数だけです。シェルへの入力は、コンソールを経由せずシリアルに送ります。[要求のキュー](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/console-mailbox.mjs#L8)・[操作の定義](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/console-contract.mjs)・[Go側の応答処理](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/guest/mailbox.go#L44)

## S3を保存できても、ゲームが復旧したことにはしない

ここで冒頭のS3に戻ります。プレイヤーはコンソールホームからS3を開き、演習用バケットの「アクセス許可」でパブリックアクセスのブロック設定を編集します。ここまでの経路ができていれば、保存はSimulatorのS3 APIへの書き込みになります。ゲーム側はコンソールから「正解」というイベントを受け取るのでなく、**そのバケットの設定を同じSimulatorから読み戻す**だけで判定できます。

たとえば4項目のうち3項目をオンにして保存すること自体は成功します。S3 APIに読み戻すと3つがオン、1つがオフで、ゲーム側のS3復旧フラグはまだ `false` です。最後の1項目もオンにして保存し、同じ読み戻しをすると `true` になる。ここで初めてS3側の条件を満たしますが、寿司店全体としての復旧にはまだ別の条件があります。

この差が出るのを確認すると、「上級編も画面の裏では正解ボタンを押しているだけではないか」という疑問に答えられます。設定を一部だけ直しても、保存できるし、後から見れば直した分は残っています。それでも完全には直っていない。欲しかったのはこの手触りでした。

[統合テスト](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/build/check-practice-guest.mjs#L139-L154) では、部分保存と全項目保存の両方でS3 APIから4項目を読み戻し、そのたびに復旧フラグも確認しています。[ビルド手順](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/README.md#build-and-acceptance) の検証済みランタイムパックと対応カーネルを用意すれば、`examples/keep-it-cold/practice` から実AWSなしで動かせます。

```sh
node build/check-practice-guest.mjs VERIFIED_PACK_DIRECTORY RELEASE_KERNEL
```

調査で使うログも、同じゲストのSimulatorに入れています。コンソールホームからCloudWatch Logsの `/tenkacloud/keep-it-cold` を開くと、温度設定やS3などを変更した履歴を見られます。ここで記録しているのは演習が明示的に書いたイベントです。本物のLambdaと同じように、ランタイムが実行ログを自動収集するところまで実装したわけではありません。[S3の変更と検証記録](https://github.com/susumutomita/TenkaCloud/pull/3634)・[CloudWatch Logsの変更](https://github.com/susumutomita/TenkaCloud/pull/3624)

## Lambdaは、4℃だけで試すと直ったように見える

S3は設定を読み戻せば判定できましたが、Lambdaのコードは、保存しただけでは何をするか分かりません。厨房が受け取りたいのは冷蔵庫の**設定温度**ではなく、センサーが送った**計測温度**です。設定も計測も4℃でしか試さなければ、コードが常に4を返していても、正しく届いたのか見分けられません。

そこで、保存済みの版に4℃と6℃の計測値を別々に渡します。6℃を渡したとき、設定は4℃のまま、計測値だけが6℃になれば、その二つを混ぜていないと確認できます。計測値のない入力は逆に拒否し、計測値を応答に含めないことも確かめます。

実行前にSimulatorからソースと `RevisionId`、必要な設定を読み出し、Python/WASIのWorkerへ渡します。検証が終わったらもう一度リビジョンと設定を確認し、その間に別の版が保存されていたら結果を使いません。古い版で成功した結果を見て、いま保存されている版も直ったことにしないためです。[入力と復旧判定](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/parity.mjs#L31)・[Worker側の実行](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/recovery-runtime.mjs#L57)

ただし、現在のWorkerは演習用です。実行できるPythonコードはハッシュで既知の版に絞っており、任意のPythonプロジェクトやLambdaの実行環境を提供してはいません。採点を振る舞いで見るところまではできましたが、好きなコードをデプロイして同じように試せるようにするのは次の課題です。また、復旧結果は参加者のブラウザにあります。そのまま第三者が信頼できる大会スコアに使うなら、別途検証できる証跡やサーバー側の採点が要ります。

## 手元で動いたものを、URLを開いた人にも届ける

ここまで手元で動いても、運営なしでURLを配るには、ブラウザが最初に受け取るものを静的サイトから配れる必要があります。試した版のSimulatorバイナリは展開後約62 MiBでした。[Cloudflare Pagesの1ファイル上限](https://developers.cloudflare.com/pages/platform/limits/#file-size) は25 MiBなので、バイナリをそのまま置くことはできません。そこでフロントのコードと別に `simulator-386.gz` を配り、ブラウザで展開して、サイズとSHA-256を確認してからLinux側に渡します。

圧縮すれば配信できますが、もう一つ厄介なのが古いファイルのキャッシュです。コンソールだけ新しくなり、Goヘルパーが前のままだと、画面もLinuxも起動するのに保存だけできない、といった壊れ方をします。そのため、ビルド時に実際の配信ファイルの名前と内容からIDを作り、同じ世代を `practice/<id>/` にまとめています。起動スクリプトだけが変わっても新しいIDになり、「古いヘルパーと新しい画面」を組み合わせにくくなります。[配布ファイルとIDの生成](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/scripts/landing/keep-it-cold-practice.ts#L44)・[公開ファイルの組み立て](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/scripts/landing/stamp-asset-versions.ts#L195)

初回起動の重さは、この構成を選んだ代償です。シェルのプロンプトが出ても、バイナリの準備、Simulatorのヘルスチェック、演習データの投入が終わるまでは、コンソールを操作できません。初期化コマンドを長い一行でシリアルへ送ると対話入力に収まらなかったので、スクリプトは共有ファイルに置き、端末からは短い一行で起動しています。画面には各段階の実際のログを出し、待っている理由が少しでも分かるようにしました。[起動処理](https://github.com/susumutomita/TenkaCloud/blob/d8e8de126a91e2f7430f4097474d47c597dadad1/examples/keep-it-cold/practice/shared-practice.mjs#L22)

開発中のChromeで約2分18秒かかった一例では、約106秒がSimulatorの初回応答待ちでした。現行の公開版のベンチマークではありませんが、そのときはWASMのダウンロードだけを小さくしても、最初の操作までは大きく縮まらないと分かりました。

## 次に作るなら、まず「保存できたが直っていない」を作る

12月11日の公開版では、ChromeでLinuxを起動し、`ls` とゲスト内のログ表示を確認できました。同じとき、Lambdaの詳細を開くと502になりました。その後S3対応が配信され、v86とSimulatorを使う統合試験では、部分修正と本修正を区別できることまで確認しています。ただ、配信中のファイルが検証済みのものと一致することと、いまの本番ブラウザで最初から最後まで遊べることは別です。最新の公開版でLambdaの編集から復旧まで通す試験と、iPhone実機でのターミナル入力は、まだ確認できていません。

別のブラウザ演習を作るなら、まずは一つのサービスに絞ります。コンソールから保存し、別の経路で同じ状態を読む。そして、**正常に保存できるけれど、ゲーム上はまだ直っていない状態**を一つ作る。今回ならS3の4項目のうち一つがオフの状態です。それを区別できたら、操作を覚えてもらう画面と、実際に何が起きたかを判断する仕組みを、別々に改善できます。

普通のシェルや既存のバイナリを持ち込みたいときは、ブラウザ内Linuxが候補になります。必要なのが上のような保存と読み戻しだけなら、Linuxをまるごと起動する必要はないかもしれません。何を実務と同じにしたいかを先に決めると、ブラウザにどこまで持ち込むべきかも決まります。

[初級編をプレー](https://tenkacloud.com/keep-it-cold/?lang=ja)・[上級編を開く](https://tenkacloud.com/keep-it-cold/?lang=ja&mode=practice)
