---
title: "一つのローカルエンドポイントでS3からCodeBuildへZIPを渡す"
emoji: "📦"
type: "tech"
topics: ["aws", "codebuild", "s3", "go", "tenkacloud"]
published: true
---

ローカルでビルドを試すとき、`StartBuild` が成功しただけでは、S3からソースを取れたかは分かりません。確認したかったのは、本番と同じAWS CLIやSDKでS3にZIPを置き、CodeBuildのプロジェクトロールに読み取りを許可したときだけビルドが進むことです。同じ手順で、権限が足りない場合にどこで止まるかまで見たい。

[TenkaCloudSimulator](https://github.com/susumutomita/TenkaCloudSimulator) では、S3を別プロセスのAWS Emulatorに任せ、IAMとCodeBuildはSimulatorで動かしました。この記事では、CLIの接続先を一つに保ちながら、この三つのサービスをどうつないだかを説明します。CodeBuildのプロジェクトとサービスロールを設定したことがある方向けです。

## 接続先は一つ、サービスの実装は二つ

今回の構成では、CLIはどのサービスにも同じURLで接続します。受け口のSimulatorが、SigV4署名のスコープに含まれるサービス名を見て、検証済みのリクエストを対応する実装に渡します。S3を呼ぶときだけCLIの設定を変える必要はありません。[AWS SDKのエンドポイント設定](https://docs.aws.amazon.com/sdkref/latest/guide/feature-ss-endpoints.html)

起動時の振り分けは、次の3行で表しています。`*` は対応するサービスの既定の行き先で、サービス名を指定した行が優先されます。

```text
--aws-route '*=aws-emulator'
--aws-route iam=tenka
--aws-route codebuild=tenka
```

別プロセスへ渡すときは、Simulatorがそのプロセス専用のローカル認証情報でリクエストに署名し直します。CLIが使った認証情報を転送する構成ではありません。各実装は別々のストアを持っているので、S3で失敗してももう一方のストアを探しません。見つからないオブジェクトに対して別の実装が成功を返すと、テストで見るべき設定ミスを隠してしまうからです。[振り分けの仕様と起動手順](https://github.com/susumutomita/TenkaCloudSimulator/blob/52f11f961ce5c9adb0b1b314bd0660356a6a0ab7/docs/aws-service-routing.md)

## ZIPを置いて、どこで失敗するかを見る

ビルド入力は、S3の `input.zip` です。ZIPに `dist/file` と次の `buildspec.yml` を入れます。この例は標準モードで動きます。`test -s` はアーカイブ内のファイルを検査する対応コマンドで、ホストのシェルを実行するわけではありません。

```yaml
version: 0.2
phases:
  build:
    commands:
      - test -s dist/file
```

CodeBuildのプロジェクトには、入力元の `type: S3` と `location: バケット名/input.zip`、サービスロールを指定します。プロジェクトがソースを参照する形は、[AWSのProjectSource API](https://docs.aws.amazon.com/codebuild/latest/APIReference/API_ProjectSource.html) に合わせています。

`StartBuild` を受けると、SimulatorはプロジェクトロールがCodeBuildを信頼していることと、対象オブジェクトへの `s3:GetObject` が許可されていることを確認します。許可されて初めて、選択したS3の実装からZIPを取得します。このロールの確認はSimulator側で行います。別プロセスがロールを引き受けるわけではありません。

その後、`BatchGetBuilds` のフェーズを見ると、ZIPを取れなかったのか、それとも取った後にコマンドが失敗したのかを区別できます。[統合テスト](https://github.com/susumutomita/TenkaCloudSimulator/blob/52f11f961ce5c9adb0b1b314bd0660356a6a0ab7/test/e2e/codebuild_service_routes.py) が検査するのは次の3通りです。

| 操作 | `DOWNLOAD_SOURCE` | `BUILD` |
| --- | --- | --- |
| 読み取りを許可し、`test -s dist/file` を実行 | `SUCCEEDED` | `SUCCEEDED` |
| ZIPはそのまま、コマンドを `exit 7` に変更 | `SUCCEEDED` | `FAILED` |
| オブジェクトの読み取り許可を外し、新規ビルドを開始 | `FAILED` | 開始しない |

12月15日にマージされた [PR #791の検証記録](https://github.com/susumutomita/TenkaCloudSimulator/pull/791) では、統合候補でAWS CLIとSDKを一つのエンドポイントに向け、10 MiBを超える合成ZIPの取得とビルドを確認しました。表は標準モードのテストの期待値です。ここで使っているAPIは [StartBuild](https://docs.aws.amazon.com/codebuild/latest/APIReference/API_StartBuild.html) と [BatchGetBuilds](https://docs.aws.amazon.com/codebuild/latest/APIReference/API_BatchGetBuilds.html) で、表の実行結果はSimulatorについてのものです。

## Node.jsを実行する場合はワーカーを分ける

ZIPにファイルがあるかを確かめるだけなら、標準モードで足ります。ZIPに入れたJavaScriptそのものを動かしたい場合は、別途Node.js 24のワーカーを明示的に起動します。GoのSimulatorは、受理した入力を専用ソケット経由で渡し、終了コードを受け取ってビルド履歴に反映します。Goのプロセスから直接ホストのシェルは起動しません。

ワーカーは信頼できる合成入力を想定しています。使い捨てのコンテナで、ネットワークやホストディレクトリを渡さずに起動します。これでNode.jsの終了コードがビルド状態に反映されるところは試せますが、ジョブ内のAWS SDK、成果物の配布、CloudWatch Logsへの配送、本番のマネージドイメージは検証の範囲外です。[CodeBuildの実装範囲とワーカーの設定](https://github.com/susumutomita/TenkaCloudSimulator/blob/52f11f961ce5c9adb0b1b314bd0660356a6a0ab7/docs/aws-codebuild.md)

## 同じチェックをローカルで走らせる

対象はSimulatorのコミット [52f11f9](https://github.com/susumutomita/TenkaCloudSimulator/commit/52f11f961ce5c9adb0b1b314bd0660356a6a0ab7) です。数値のループバックアドレス上で使い捨てのAWS Emulatorを起動し、`EMULATOR_DIR` にそのローカルのポートディレクトリの絶対パスを設定します。AWS CLI v2とPython 3を用意し、リポジトリのルートで実行します。実AWSの認証情報は使いません。

```sh
make build
python3 -B test/e2e/codebuild_service_routes.py "$EMULATOR_DIR"
```

このテストが起動するのは標準モードです。まず権限を持つロールでZIPを読めることを確認し、次に同じオブジェクトの許可だけを外して `DOWNLOAD_SOURCE` で止まることを確認できます。正常経路と失敗経路で、CLIの接続先もS3オブジェクトも変えずに比べられます。
