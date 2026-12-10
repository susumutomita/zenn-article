---
title: "ブラウザ内のLinuxにAWS互換APIを置き、Lambdaの修正で冷蔵庫を復旧させる"
emoji: "🧊"
type: "tech"
topics: ["linux", "wasm", "aws", "tenkacloud"]
published: false
---

ブラウザでLinuxを起動できても、その中の `127.0.0.1` にページのJavaScriptから直接つながるわけではありません。それでも、ブラウザのAWS風コンソールから、Linux内で動くSimulatorのLambdaを編集したい。TenkaCloudの演習「冷蔵庫を守れ」で一番作りがいがあったのは、この間をどうつなぐかでした。

## 何を実際に操作できるようにしたか

演習では、冷蔵庫の温度設定が70℃になっています。まず4℃に戻して食材を守り、それからログを読み、Lambdaとクラウド側の設定を直します。一時的に冷えただけではクリアになりません。厨房が計測値を受け取り、営業できる状態まで戻ったことを確認します。

初級は入力なしで二つのラウンドを進められます。上級で覚え直してほしくなかったので、冷蔵庫、ログ、AWS画面の並びは共通にしました。上級で差し替えるのは、ログを読む端末と、設定を変更するコンソールです。

## 1. 同じLinuxゲストに端末とSimulatorを置く

[v86](https://github.com/copy/v86)でLinuxゲストを起動し、32ビット向けにビルドした[TenkaCloud Simulator](https://github.com/susumutomita/TenkaCloudSimulator)をゲスト内のループバックで待ち受けさせます。ゲームはブラウザのページに残します。

```text
ブラウザのページ
  ターミナル ── シリアル ──→ Linuxのシェル
  AWSパネル ─── 共有ファイル ─→ Linux内のヘルパー ─→ Simulator
                   ↑                                  │
                   └──────────── 操作結果 ──────────────┘
```

ターミナルの出力は画面で作った文字列ではなく、ゲストのシリアル出力です。たとえば `ls` で見えるファイルは実際にLinux内にあります。一方、この演習の入力欄は自由なホスト操作にはせず、調査と復旧に必要なコマンドに限定しています。

起動時にも一つ落とし穴がありました。初期化コマンドを長い1行にしてシリアル端末へ送ると、ゲスト側の入力行の上限に当たります。初期化の内容は共有ファイルに置き、端末にはそのファイルを読み込む指示だけ送る形に変えました。また、シェルが出た時点と、Simulatorが起動して演習データを入れ終えた時点を分けています。[ゲストの起動処理](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/shared-practice.mjs)

## 2. ブラウザとゲストの間は「番号付きの受け渡し箱」にする

ブラウザ側からゲストのループバックへ直にHTTPを投げる代わりに、v86の共有ファイルを使いました。

1. AWSパネルの操作を、一覧、設定の読み取り、対象Lambdaのソース更新など、演習で必要な種類に変換する。
2. 操作に番号を付け、JSONとして共有領域に置く。
3. Linux側のGoヘルパーが読み取り、ゲスト内のSimulatorへHTTPで送る。結果を書き終えてから応答ファイルの名前を確定する。
4. ブラウザが同じ番号の応答を待って、コンソールに返す。

端末のシリアルと、コンソールの操作経路は分けています。コンソールから来たデータをシェル文字列として実行しません。また、応答を確認できなかったときは、同じ操作を黙って再送しないようにしました。「操作が反映されたが返事だけ届かなかった」場合と、「まだ反映されていない」場合を区別できないからです。[ブラウザ側の受け渡し](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/console-mailbox.mjs) / [ゲスト側の実装](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/guest/mailbox.go)

## 3. 「デプロイ成功」をクリア扱いしない

コードの更新に成功しても、その版が温度データを厨房へ渡せるとは限りません。そこで判定時は、Simulatorから現在のソースとリビジョン、設定値を読み戻します。

温度データを渡せるかは、読み戻した演習用のPythonハンドラーに、別のWeb Worker内のPython/WASIで模擬計測を入力して確かめます。ここはSimulatorのLambda Invokeを再現したと主張する部分ではありません。扱うコードを演習用の既知の版に絞り、設定参照には読み取った値だけを渡しています。判定中に別のリビジョンへ更新されていたら、古い版の結果でクリアにしません。さらに、ストレージの公開制限、一時ポリシーの解除、営業再開も読み戻してから判定します。[読み戻しと判定](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/shared-practice.mjs#L158) / [Python/WASI側の実行](https://github.com/susumutomita/TenkaCloud/blob/58c4c004c63e1ff7252564debd03ddf21adc4d6e/examples/keep-it-cold/practice/recovery-runtime.mjs)

## 今できることと、まだできないこと

[PR #3600](https://github.com/susumutomita/TenkaCloud/pull/3600) はマージ済みです。隔離したChromeの検証版では、Linux起動、SimulatorコンソールからのLambda更新、復旧判定まで通しました。実AWSのアカウントや資格情報は使っていません。公開サイトへの上級モードの配信と、端末が変わっても安定して起動するかの確認は残っています。ブラウザ側で動く分、初回に読み込むファイルのサイズや起動時間もそのまま利用者に返ってきます。

この形なら、同じ演習を初級では操作の流れとして覚え、上級ではログ、リビジョン、読み戻しを使って自分の手で確かめられます。ブラウザでLinuxが起動したことより、Lambdaの画面で押した「更新」が冷蔵庫の復旧条件につながったところが、この試作の肝です。
