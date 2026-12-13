---
title: "ブラウザ内のLinuxにAWS互換APIを置き、Lambdaの修正で冷蔵庫を復旧させる"
emoji: "🧊"
type: "tech"
topics: ["linux", "wasm", "aws", "tenkacloud"]
published: false
---

ブラウザでLinuxを起動できても、その中の`127.0.0.1`にページのJavaScriptから直接つながるわけではありません。それでも、ブラウザのAWS風コンソールから、Linux内で動くSimulatorのLambdaを編集したい。TenkaCloudの冷蔵庫演習で一番作りがいがあったのは、この間をどうつなぐかでした。

## 何を実際に操作できるようにしたか

演習では、冷蔵庫の温度設定が70℃になっています。まず4℃に戻して食材を守り、それからログを読み、Lambdaとクラウド側の設定を直します。一時的に冷えただけではクリアになりません。厨房が計測値を受け取り、営業できる状態まで戻ったことを確認します。

初級は文字を入力せずに2つのラウンドを進められます。上級も冷蔵庫、調査、AWSの並びは同じです。調査にはLinuxのターミナルを使い、AWSタブは演習用Simulatorのコンソールホームから始まります。サービス検索からLambda、CloudWatch Logs、S3を開けます。

## 1. 同じLinuxゲストに端末とSimulatorを置く

[v86](https://github.com/copy/v86)でLinuxゲストを起動し、32ビット向けにビルドした[TenkaCloud Simulator](https://github.com/susumutomita/TenkaCloudSimulator)をゲスト内のループバックで待ち受けさせます。ゲームはブラウザのページに残します。

```text
ブラウザのページ
  ターミナル ── シリアル ──→ Linuxのシェル
  AWSパネル ─── 共有ファイル ─→ Linux内のヘルパー ─→ Simulator
                   ↑                                  │
                   └──────────── 操作結果 ──────────────┘
```

ターミナルの出力は画面で作った文字列ではなく、ゲストのシリアル出力です。たとえば`ls`で見えるファイルは実際にLinux内にあります。この端末が接続するのは演習用のゲストで、参加者のPCのシェルではありません。

起動時にも1つ落とし穴がありました。初期化コマンドを長い1行にしてシリアル端末へ送ると、ゲスト側の入力行の上限に当たります。初期化の内容は共有ファイルに置き、端末にはそのファイルを読み込む指示だけ送る形に変えました。また、シェルが出た時点と、Simulatorが起動して演習データを入れ終えた時点を分けています。[ゲストの起動処理](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/shared-practice.mjs)

## 2. ブラウザとゲストの間は「番号付きの受け渡し箱」にする

ブラウザ側からゲストのループバックへ直にHTTPを投げる代わりに、v86の共有ファイルを使いました。

1. AWSパネルの操作を、一覧、設定の読み取り、対象Lambdaのソース更新など、演習で必要な種類に変換する。
2. 操作に番号を付け、JSONとして共有領域に置く。
3. Linux側のGoヘルパーが読み取り、ゲスト内のSimulatorへHTTPで送る。結果を書き終えてから応答ファイルの名前を確定する。
4. ブラウザが同じ番号の応答を待って、コンソールに返す。

端末のシリアルと、コンソールの操作経路は分けています。コンソールから来たデータをシェル文字列として実行しません。また、応答を確認できなかったときは、同じ操作を黙って再送しないようにしました。「操作が反映されたが返事だけ届かなかった」場合と、「まだ反映されていない」場合を区別できないからです。[ブラウザ側の受け渡し](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/console-mailbox.mjs)/[ゲスト側の実装](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/guest/mailbox.go)

### S3の「変更を保存」はゲーム専用のボタンではない

コンソールホームからS3を開き、演習用バケットの「アクセス許可」で「パブリックアクセスをブロック」を編集します。確認して保存すると、4項目の設定が共有ファイルを通ってGoヘルパーへ届きます。ヘルパーがゲスト内のSimulatorのS3 APIに書き込み、復旧判定も同じバケットの設定を読み戻します。画面で押したボタンを数えるのではなく、保存された設定で判定するのがポイントです。

たとえば、4項目のうち一部だけを有効にして保存することはできますが、S3の復旧条件は満たしません。4項目すべてを有効にすると条件を満たします。この違いはv86上で確認しました。接続先は演習用の空バケット1つだけで、実AWSのバケットや資格情報には触れません。[S3設定画面とゲスト側の変更（PR #3634）](https://github.com/susumutomita/TenkaCloud/pull/3634/files)

## 3. 「デプロイ成功」をクリア扱いしない

コードの更新に成功しても、その版が温度データを厨房へ渡せるとは限りません。そこで判定時は、Simulatorから現在のソースとリビジョン、設定値を読み戻します。

温度データを渡せるかは、読み戻した演習用のPythonハンドラーに、別のWeb Worker内のPython/WASIで模擬計測を入力して確かめます。4℃と6℃がそれぞれそのまま転送されることと、測定値のない入力が拒否されることを確認します。設定温度は4℃なので、ハンドラーがいつも4を返すだけなら6℃のテストで落ちます。これはSimulatorの汎用Lambda Invokeではなく、演習専用の実行経路です。デプロイできるソースにはまだ制限があります。判定中に別のリビジョンへ更新されていたら古い版ではクリアにせず、S3の公開制限、一時ポリシーの解除、営業再開も読み戻します。[リビジョンと判定の変更（PR #3630）](https://github.com/susumutomita/TenkaCloud/pull/3630)・[読み戻しと判定](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/shared-practice.mjs#L158)/[Python/WASI側の実行](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/recovery-runtime.mjs)

## 4. 配信するファイルが変わったら、URLも変える

Linuxは動いたものの、そのままではCloudflare Pagesに置けません。たとえばSimulatorの実行ファイルは展開後に約62 MiBありますが、[Pagesの上限](https://developers.cloudflare.com/pages/platform/limits/#file-size)は1ファイル25 MiBです。そこで、カーネルやv86のWASMとは別に、Simulatorを `simulator-386.gz` として配信します。ブラウザが起動時に展開し、サイズとSHA-256を照合してからゲストへ渡します。[ブラウザ側の読み込み](https://github.com/susumutomita/TenkaCloud/blob/8a97f801ec53edf3d6b0b4b76c51e181a6f94ad9/examples/keep-it-cold/practice/shared-practice.mjs#L44)

もう一つ困るのが、「画面は新しいのに、起動用のJavaScriptだけ古い」という組み合わせです。Pagesのビルド時に同梱ファイルのSHA-256を一つずつ照合し、起動用のJavaScriptは画面と同じコミットのものを使います。そのうえで、実際に置くファイルの内容から `practice/<id>/` のIDを作ります。たとえば起動処理だけを修正しても、ファイルの中身が変わるので参照先も変わります。これなら、ブラウザのキャッシュに古い起動ファイルが残っていても、新しい画面からはそのURLを読みません。[ハッシュの計算](https://github.com/susumutomita/TenkaCloud/blob/8a97f801ec53edf3d6b0b4b76c51e181a6f94ad9/scripts/landing/keep-it-cold-practice.ts#L43)・[Pagesへの配置](https://github.com/susumutomita/TenkaCloud/blob/8a97f801ec53edf3d6b0b4b76c51e181a6f94ad9/scripts/landing/stamp-asset-versions.ts#L161)

## どこまで確認したか（2026年12月13日）

[上級編](https://tenkacloud.com/keep-it-cold/?lang=ja&mode=practice)は公開済みです。12月11日の公開版では、本番のChromeでLinuxを起動し、`ls`で`app`、`bin`、`logs`が返ることと、ログボタンでゲスト内のファイルを読めることを確認しました。同じ確認時にLambda詳細で502が出ました。これはその日の公開版での結果です。[当時の公開変更（PR #3610）](https://github.com/susumutomita/TenkaCloud/pull/3610)

その後は、コンソールホームからCloudWatch Logsの演習用ロググループ `/tenkacloud/keep-it-cold` を開けるようにしました。12月13日の公開版にはS3の設定変更も入り、保存と読み戻し、復旧条件への反映は同じ配布物を使ったv86検証で確認しました。最新の本番ブラウザでLambdaの編集から復旧まで通した結果と、iPhone実機のターミナル入力は、ここでは確認できていません。[CloudWatch Logsの変更（PR #3624）](https://github.com/susumutomita/TenkaCloud/pull/3624)・[S3の変更（PR #3634）](https://github.com/susumutomita/TenkaCloud/pull/3634)

ブラウザ内で動かせば演習用のサーバーやAWSアカウントを参加者ごとに用意せずに済みます。その代わり、初回にゲストイメージとSimulatorを読み込み、演習データを入れ終わるまで待つ必要があります。上級編の起動画面は、どこまで進んだかをログに出しています。
