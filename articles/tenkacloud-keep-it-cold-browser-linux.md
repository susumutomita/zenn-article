---
title: "ブラウザ内のLinuxにAWS互換APIを置き、Lambdaの修正で冷蔵庫を復旧させる"
emoji: "🧊"
type: "tech"
topics: ["linux", "wasm", "aws", "tenkacloud"]
published: false
---

ブラウザでLinuxを起動できても、その中の`127.0.0.1`にページのJavaScriptから直接つながるわけではありません。それでも、ブラウザのAWS風コンソールから、Linux内で動くSimulatorのLambdaを編集したい。TenkaCloudの演習「冷蔵庫を守れ」で一番作りがいがあったのは、この間をどうつなぐかでした。

## 何を実際に操作できるようにしたか

演習では、冷蔵庫の温度設定が70℃になっています。まず4℃に戻して食材を守り、それからログを読み、Lambdaとクラウド側の設定を直します。一時的に冷えただけではクリアになりません。厨房が計測値を受け取り、営業できる状態まで戻ったことを確認します。

初級は文字を入力せずに2つのラウンドを進められます。上級でも操作する場所を覚え直さなくて済むように、冷蔵庫、調査、AWSの並びは同じです。中央の「ログ」が上級では「ターミナル」に変わり、AWS画面は演習用Simulatorに接続します。

## 1. 同じLinuxゲストに端末とSimulatorを置く

[v86](https://github.com/copy/v86)でLinuxゲストを起動し、32ビット向けにビルドした[TenkaCloud Simulator](https://github.com/susumutomita/TenkaCloudSimulator)をゲスト内のループバックで待ち受けさせます。ゲームはブラウザのページに残します。

```text
ブラウザのページ
  ターミナル ── シリアル ──→ Linuxのシェル
  AWSパネル ─── 共有ファイル ─→ Linux内のヘルパー ─→ Simulator
                   ↑                                  │
                   └──────────── 操作結果 ──────────────┘
```

ターミナルの出力は画面で作った文字列ではなく、ゲストのシリアル出力です。たとえば`ls`で見えるファイルは実際にLinux内にあります。一方、入力できるのは調査と復旧のコマンドだけです。ホストのコマンドは実行しません。

起動時にも1つ落とし穴がありました。初期化コマンドを長い1行にしてシリアル端末へ送ると、ゲスト側の入力行の上限に当たります。初期化の内容は共有ファイルに置き、端末にはそのファイルを読み込む指示だけ送る形に変えました。また、シェルが出た時点と、Simulatorが起動して演習データを入れ終えた時点を分けています。[ゲストの起動処理](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/shared-practice.mjs)

## 2. ブラウザとゲストの間は「番号付きの受け渡し箱」にする

ブラウザ側からゲストのループバックへ直にHTTPを投げる代わりに、v86の共有ファイルを使いました。

1. AWSパネルの操作を、一覧、設定の読み取り、対象Lambdaのソース更新など、演習で必要な種類に変換する。
2. 操作に番号を付け、JSONとして共有領域に置く。
3. Linux側のGoヘルパーが読み取り、ゲスト内のSimulatorへHTTPで送る。結果を書き終えてから応答ファイルの名前を確定する。
4. ブラウザが同じ番号の応答を待って、コンソールに返す。

端末のシリアルと、コンソールの操作経路は分けています。コンソールから来たデータをシェル文字列として実行しません。また、応答を確認できなかったときは、同じ操作を黙って再送しないようにしました。「操作が反映されたが返事だけ届かなかった」場合と、「まだ反映されていない」場合を区別できないからです。[ブラウザ側の受け渡し](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/console-mailbox.mjs)/[ゲスト側の実装](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/guest/mailbox.go)

## 3. 「デプロイ成功」をクリア扱いしない

コードの更新に成功しても、その版が温度データを厨房へ渡せるとは限りません。そこで判定時は、Simulatorから現在のソースとリビジョン、設定値を読み戻します。

温度データを渡せるかは、読み戻した演習用のPythonハンドラーに、別のWeb Worker内のPython/WASIで模擬計測を入力して確かめます。ここはSimulatorのLambda Invokeを再現したと主張する部分ではありません。扱うコードを演習用の既知の版に絞り、設定参照には読み取った値だけを渡しています。判定中に別のリビジョンへ更新されていたら、古い版の結果でクリアにしません。さらに、ストレージの公開制限、一時ポリシーの解除、営業再開も読み戻してから判定します。[読み戻しと判定](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/shared-practice.mjs#L158)/[Python/WASI側の実行](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/recovery-runtime.mjs)

## 4. 配信するファイルが変わったら、URLも変える

Linuxは動いたものの、そのままではCloudflare Pagesに置けません。たとえばSimulatorの実行ファイルは展開後に約62 MiBありますが、[Pagesの上限](https://developers.cloudflare.com/pages/platform/limits/#file-size)は1ファイル25 MiBです。そこで、カーネルやv86のWASMとは別に、Simulatorを `simulator-386.gz` として配信します。ブラウザが起動時に展開し、サイズとSHA-256を照合してからゲストへ渡します。[ブラウザ側の読み込み](https://github.com/susumutomita/TenkaCloud/blob/8a97f801ec53edf3d6b0b4b76c51e181a6f94ad9/examples/keep-it-cold/practice/shared-practice.mjs#L44)

もう一つ困るのが、「画面は新しいのに、起動用のJavaScriptだけ古い」という組み合わせです。Pagesのビルド時に同梱ファイルのSHA-256を一つずつ照合し、起動用のJavaScriptは画面と同じコミットのものを使います。そのうえで、実際に置くファイルの内容から `practice/<id>/` のIDを作ります。たとえば起動処理だけを修正しても、ファイルの中身が変わるので参照先も変わります。これなら、ブラウザのキャッシュに古い起動ファイルが残っていても、新しい画面からはそのURLを読みません。[ハッシュの計算](https://github.com/susumutomita/TenkaCloud/blob/8a97f801ec53edf3d6b0b4b76c51e181a6f94ad9/scripts/landing/keep-it-cold-practice.ts#L43)・[Pagesへの配置](https://github.com/susumutomita/TenkaCloud/blob/8a97f801ec53edf3d6b0b4b76c51e181a6f94ad9/scripts/landing/stamp-asset-versions.ts#L161)

## 今できることと、まだできないこと

[上級編](https://tenkacloud.com/keep-it-cold/?lang=ja&mode=practice)は公開済みです。本番のChromeでは、Linuxを起動し、ターミナルで `ls` を実行して `app`、`bin`、`logs` が返ることを確認しました。「アプリのログ」「AWSのログ」のボタンも、画面に保存した見本を出すのではなく、Linux内のファイルを読みます。どちらも本番で出力を確認できました。[公開時の変更（PR #3610）](https://github.com/susumutomita/TenkaCloud/pull/3610)

SimulatorコンソールでLambdaを更新して復旧判定まで通せたのは、隔離したChromeの検証版です。本番では関数の詳細を開く時点で502が出ており、更新から復旧までの通し確認はできていません。iPhone実機でのターミナル入力も未確認です。実AWSのアカウントや資格情報は使っていません。

ブラウザ内で動かせば演習用のサーバーやAWSアカウントを参加者ごとに用意せずに済みます。その代わり、初回にゲストイメージとSimulatorを読み込み、演習データを入れ終わるまで待つ必要があります。上級編の起動画面は、どこまで進んだかをログに出しています。
