---
title: "Cloud Mapの検出結果は、登録リビジョンが同じでも変わる"
emoji: "🧭"
type: "tech"
topics: ["aws", "cloudmap", "go", "oss"]
published: true
---

Cloud Mapの `DiscoverInstances` を使い、正常なインスタンスだけを接続先にしたいとします。候補一覧をキャッシュするとき、`InstancesRevision` が同じなら前の一覧を使い続けてよいでしょうか。ヘルス状態で絞り込んでいるなら、それでは古い候補が残ります。

この記事は、AWS SDKでサービス検出を呼ぶクライアントや、その試験環境を書く人向けです。TenkaCloud SimulatorにCloud MapのHTTP名前空間を実装したときのテストを例に、リビジョンで分かることと、別に確認すべきことを整理します。対象は2026年11月29日の [コミット `8d95c98`](https://github.com/susumutomita/TenkaCloudSimulator/commit/8d95c9851fe5cb8e41938ea28f3efb368e5f01bf) です。

## 登録を変えずに、検出される候補を変える

HTTP名前空間 `orders` に、カスタムヘルスを有効にしたサービス `api` を作ります。そこへ `blue-1` を正常なインスタンスとして登録します。下の表は動作を説明する例です。名前とリビジョンの記号は説明用で、実行ログではありません。

| 操作や時点 | `DiscoverInstances` の正常な候補 | リビジョン |
| --- | --- | --- |
| `blue-1` の登録後 | `blue-1` | R |
| `UNHEALTHY` を通知した直後 | `blue-1` | R |
| 通知から30秒が経過した後 | なし | R |
| `blue-1` の登録解除後 | なし | Rより新しい値 |

AWSの [DiscoverInstancesの仕様](https://docs.aws.amazon.com/cloud-map/latest/api/API_DiscoverInstances.html) では、登録・解除でリビジョンが更新され、ヘルス状態の変更では更新されません。また、[カスタムヘルスの仕様](https://docs.aws.amazon.com/cloud-map/latest/api/API_HealthCheckCustomConfig.html) では、外部から通知された状態を約30秒後に反映します。Cloud Mapが登録先を直接監視するわけではありません。

ここで重要なのは、3行目と4行目で候補一覧は同じでも、登録の状態は違うことです。3行目ではインスタンスがまだ登録されているので、`HealthStatus: ALL` を指定すれば、ヘルス状態も含めて読み返せます。

## クライアントが保存するものを分ける

登録・解除を検知するだけなら、`InstancesRevision` は手がかりになります。一方、障害時に接続先から除外したいクライアントは、リビジョンが変わらなくても、必要な間隔で `DiscoverInstances` を呼び直す必要があります。

キャッシュを使うなら、まず「異常を通知してから、クライアントが古い接続先を何秒使い続けてもよいか」を決めます。Cloud Map側の反映待ちに、クライアント側の更新待ちが加わるからです。すでに張っている接続の再利用や、リクエスト失敗時の再試行は、サービス検出とは別に設計します。

`HEALTHY_OR_ELSE_ALL` を指定した場合は、正常な候補がないときに異常な候補も戻ります。可用性を優先して最後の候補に試すのか、異常な接続先には一切送らないのかで、選ぶフィルターが変わります。

## Simulatorで何を確認したか

実装では、登録・解除の結果と検出リビジョンを同じSQLiteトランザクションで更新します。登録だけが保存され、リビジョンが前のまま残る状態を作らないためです。ヘルス通知は別の状態として扱い、反映時刻を過ぎても登録のリビジョンは変えません。

[Goのテスト](https://github.com/susumutomita/TenkaCloudSimulator/blob/8d95c9851fe5cb8e41938ea28f3efb368e5f01bf/internal/aws/catalog/cloudmap_test.go) では、時計を進めながら「反映前は1件、反映後は0件、それでもリビジョンは同じ」を確認しています。同じテストで、正常な候補がなくなったあとに `HEALTHY_OR_ELSE_ALL` なら候補が戻ることも検査します。

[PR #668](https://github.com/susumutomita/TenkaCloudSimulator/pull/668) には、通常ビルドを使ったSDKでの登録・検出・解除、30秒の遅延、再起動後の読み戻し、2チームの分離、画面とAPIの照合が記録されています。この記事の例を別に実行した結果ではありません。実AWSとの比較試験や性能測定も行っていません。

対象はローカルのHTTP検出です。権限を付けたユーザーで `DiscoverInstances` を呼び出す場合、Simulatorでは名前空間とサービス両方への権限が必要です。DNSレコード、DNSのTTL、Route 53の監視、別アカウントとの共有には対応していません。IPアドレスとポートは属性として返りますが、Simulatorは登録先に接続しません。[対応範囲とローカル上限](https://github.com/susumutomita/TenkaCloudSimulator/blob/8d95c9851fe5cb8e41938ea28f3efb368e5f01bf/docs/cloud-map.md) に詳細を載せています。

クライアント側の回帰試験を一つ足すなら、登録を変えずにヘルスだけを落とし、リビジョンが同じでもクライアントが古い接続先を使い続けないかを確認します。
